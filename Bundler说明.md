# Bundler 是什么

本文说明 [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337) 中 **Bundler（打包器）** 的定义、作用，以及它与链节点、EntryPoint、Skandha 等组件的关系。

BOT 链上选用的 Bundler 实现为 [Skandha](./Skandha说明.md)，部署步骤见 [部署指南](./总览与部署.md)。

---

## 1. 定义

**Bundler** 是 ERC-4337 协议里的一类 **链下服务**，负责：

1. 接收用户提交的 **UserOperation（UserOp）**
2. 按规范 **校验** UserOp 是否合法
3. 将多条 UserOp **打包** 成一笔链上交易
4. 调用链上 **EntryPoint** 合约的 `handleOps`，把 UserOp **送上链执行**

可以把它理解成 4337 世界里的 **「交易打包商 + 专用 RPC 网关」**：

- 对用户 / DApp：提供 `eth_sendUserOperation` 等接口
- 对区块链：只提交普通的 `handleOps` 交易（和 MetaMask 发的 EOA 交易一样进 TxPool）

> Bundler 是 **协议角色**，不是某个固定软件。Skandha、eth-infinitism/bundler、Stackup 等都是 Bundler 的 **不同实现**。

---

## 2. 为什么需要 Bundler

### 2.1 普通 EOA 交易 vs UserOp

| | 普通交易（EOA） | UserOperation（4337） |
|--|----------------|----------------------|
| 提交方式 | `eth_sendRawTransaction` | `eth_sendUserOperation` |
| 谁签名 | EOA 私钥 | Smart Account 逻辑 + 授权 |
| 链节点是否原生支持 | ✅ geth 直接进 TxPool | ❌ **不能**直接进 TxPool |
| 上链形式 | 单笔 tx | 多条 UserOp 打包进一笔 `handleOps` tx |

BOT geth（以及以太坊主网 geth）**只认识标准交易**，不知道 UserOp 这种结构。  
若没有 Bundler，UserOp **无法到达 EntryPoint**，智能账户也就 **无法执行**。

### 2.2 ERC-4337 的设计目标

4337 要求 **不改共识、不改链客户端**，账户抽象全部在 **合约 + 链下基础设施** 完成。Bundler 就是这条链路里 **链下侧的关键一环**。

```text
没有 Bundler：
  UserOp ──X──► geth TxPool ──X──► 出块执行

有 Bundler：
  UserOp ──► Bundler ──► handleOps 普通 tx ──► geth TxPool ──► EntryPoint ──► 执行
```

---

## 3. 在整体架构中的位置

```mermaid
sequenceDiagram
    participant User as 用户 / DApp
    participant SA as Smart Account
    participant B as Bundler
    participant RPC as 链 RPC (geth)
    participant EP as EntryPoint
    participant V as Validator 出块

    User->>SA: 构造 UserOp 并签名
    User->>B: eth_sendUserOperation
    B->>B: 校验 + 进入 Bundler mempool
    B->>RPC: eth_call 模拟
    B->>RPC: eth_sendRawTransaction(handleOps)
    RPC->>V: 交易进入 TxPool
    V->>EP: 区块内执行 handleOps
    EP->>EP: 执行各 UserOp
    B-->>User: eth_getUserOperationReceipt
```

### 4337 组件分工

| 组件 | 位置 | 作用 |
|------|------|------|
| **Smart Account** | 链上合约 | 用户账户逻辑，验证 UserOp 签名与 nonce |
| **Account Factory** | 链上合约 | 首次使用时部署 Smart Account |
| **EntryPoint** | 链上合约 | 统一入口，执行 `handleOps` / `handleAggregatedOps` |
| **Paymaster** | 链上合约（可选） | 为用户代付 Gas |
| **Aggregator** | 链上合约（可选） | 聚合多个签名，降低 calldata |
| **Bundler** | **链下服务** | 接收 UserOp、打包、提交 `handleOps` |
| **链节点 (geth)** | 链上基础设施 | 存储、广播、执行普通交易、出块 |

---

## 4. Bundler 具体做什么

### 4.1 接收 UserOp

- 监听 DApp / SDK 发来的 **`eth_sendUserOperation`**
- 返回 UserOp hash，供后续查询

### 4.2 校验（Validation）

在本地或通过 `eth_call` 模拟，检查例如：

- 签名是否正确
- nonce 是否合法
- gas 限制与 gas 价格是否满足规则
- Paymaster 是否有效（若使用）
- **Opcode 限制**（禁止 UserOp 验证阶段使用危险 opcode）
- Smart Account / Factory / Paymaster 的 **stake** 要求（防 DoS）

校验失败的 UserOp **不会被打包**。

### 4.3 维护 Bundler Mempool

- 存放 **已通过校验、等待打包** 的 UserOp
- 与 geth TxPool **分离**（UserOp 不在 geth 的 pending 里，直到被打包成 `handleOps`）
- 不同 Bundler 实现 / 版本对 mempool 是否 P2P 共享策略不同（EntryPoint v0.7 常见为 **单节点本地池**）

### 4.4 打包（Bundling）

- 从 mempool 选取一条或多条 UserOp
- 组装为对 EntryPoint 的 **`handleOps(userOps, beneficiary)`** 调用数据
- 形成一笔 **普通 EOA 交易**（`to = EntryPoint`，`data = handleOps(...)`）

### 4.5 提交上链（Submission）

- 使用 **Relayer EOA** 私钥对打包交易签名
- 通过 **`eth_sendRawTransaction`** 发给链 RPC
- Relayer **支付** 该笔 `handleOps` 交易的 Gas；可从 EntryPoint 获得部分费用补偿（`beneficiary`）

### 4.6 查询服务

提供 4337 扩展 RPC，例如：

| 方法 | 作用 |
|------|------|
| `eth_estimateUserOperationGas` | 估算 UserOp gas |
| `eth_getUserOperationByHash` | 查询 UserOp |
| `eth_getUserOperationReceipt` | 查询执行结果 |
| `eth_supportedEntryPoints` | 支持的 EntryPoint 列表 |

这些接口由 **Bundler 提供**，**不是** geth 标准 RPC。

---

## 5. Bundler 不做什么

| Bundler 不做 | 谁负责 |
|--------------|--------|
| 出块、共识 | Validator / Parlia |
| 存储全链状态 | geth |
| 替用户签署 UserOp | Smart Account + 用户密钥 / Session Key |
| 部署 EntryPoint | 链上一次性部署（运维 / 治理） |
| 保证 UserOp 一定上链 | 仅提交交易；是否进块取决于 Gas、网络、出块节点 |

---

## 6. 与矿工 / Validator 的关系

```text
Bundler          ≠  矿工 / Validator
Bundler          ≈  UserOp 的「区块构建者」（Block Builder 的一种特例）
Validator        =  把 Bundler 提交的 handleOps tx 打进区块的一方
```

流程简述：

1. Bundler 发出 `handleOps` 交易 → 进入 **TxPool**
2. Validator 出块时从 TxPool 选取交易（按 gas 等规则）
3. 区块执行时 **EntryPoint** 在链上执行 UserOp

因此：

- **仅有 Bundler、Validator 不出块** → UserOp 长期 pending
- **仅有 Validator、无 Bundler** → 无人把 UserOp 转成 `handleOps`，4337 不可用
- **RPC 节点不挖矿** → 可把 tx 收进本地池，但需 **P2P 同步到 Validator** 才会上链

---

## 7. Relayer 与 Bundler

| 概念 | 含义 |
|------|------|
| **Bundler** | 整个服务 / 软件（Skandha 进程） |
| **Relayer** | Bundler 内部用于 **签名并发送** `handleOps` 交易的 **EOA 账户** |

一个 Bundler 可配置多个 Relayer 私钥，用于：

- 负载分担
- 余额轮换（某个 Relayer 余额低时换 fee collector）

Relayer 须持有 **原生代币** 支付 Gas。在 BOT 链上还需满足节点 **`miner.gasprice`** 等池内最低 gas 要求。

---

## 8. Bundler RPC 与链 RPC

典型部署中会有 **两个 RPC 入口**：

| 服务 | 地址示例 | 调用方 | 典型方法 |
|------|----------|--------|----------|
| **链 RPC** | `https://rpc-dev.bohr.life:8545` | 所有人 | `eth_blockNumber`、`eth_call`、`eth_getBalance` |
| **Bundler RPC** | `http://bundler:14337/rpc/` | DApp / 4337 SDK | `eth_sendUserOperation`、`eth_estimateUserOperationGas` |

Bundler 内部会 **作为客户端** 调用链 RPC（模拟 + 发交易），两者 **不能互相替代**。

---

## 9. 常见 Bundler 实现

| 实现 | 语言 | 说明 |
|------|------|------|
| [Skandha](https://github.com/etherspot/skandha) | TypeScript | Etherspot 维护，BOT 链文档采用 **v0.7** |
| [eth-infinitism/bundler](https://github.com/eth-infinitism/bundler) | Go | EIP 作者团队参考实现 |
| [stackup-bundler](https://github.com/stackup-wallet/stackup-bundler) | — | 常用开源方案 |
| Pimlico / Alchemy AA | 托管 | 公链 SaaS；**私链 / BOT 链需自托管** |

实现不同，**Bundler 协议角色相同**：都需对接 EntryPoint、都提供 Bundler RPC、都用 Relayer 发 `handleOps`。

---

## 10. 我们链上有 Bundler 吗？

**结论：链上已有 4337 合约，但还没有运行 Bundler 服务。**

| 层级 | BOT 开发链（9688）现状 |
|------|------------------------|
| **geth 内置 Bundler** | ❌ 无（也不需要） |
| **链上 EntryPoint / Factory** | ✅ 已部署 |
| **链上 Multicall3** | ✅ 已部署 |
| **Skandha 等 Bundler 进程** | ❌ **待部署**（文档中 Bundler RPC 仍为「待部署」） |

因此：

- **MetaMask 普通 EOA 转账** — 不依赖 Bundler，走 `eth_sendRawTransaction` 即可（你们已成功发过交易）。
- **ERC-4337 智能账户 / `eth_sendUserOperation`** — 必须 **额外部署 Skandha**（或其它 Bundler），并配置 [skandha-config.dev.example.json](./skandha-config.dev.example.json)。

合约地址见 [开发链9688.md](./开发链9688.md)。

---

## 11. Bundler 与 Builder 的区别

两个词都带「打包」含义，但在 **BOT / BSC 体系里指完全不同的东西**：

| | **Bundler（ERC-4337）** | **Builder（MEV / 出块竞价）** |
|--|-------------------------|------------------------------|
| **协议** | [EIP-4337](https://eips.ethereum.org/EIPS/eip-4337) 账户抽象 | BSC 系 **MEV** 出块竞价（`miner.Mev` 配置） |
| **打包对象** | **UserOperation**（4337 用户操作） | **区块 bid**（整块或部分交易排序方案） |
| **上链形式** | 一笔 `handleOps` **普通交易** → EntryPoint | Validator **直接出块**，块内交易由 bid 决定 |
| **是否在 geth 里** | ❌ 独立链下服务（如 Skandha） | ✅ 矿工侧逻辑：`miner/worker.go`、`MevConfig.Builders` |
| **配置位置** | Skandha 的 `config.json` | `config.toml` → `[Eth.Miner.Mev]`、`Builders` 列表 |
| **典型参与者** | DApp、4337 SDK、Relayer EOA | 外部 MEV Builder 地址 + URL，向 **Validator** 发 bid |
| **与 EntryPoint** | 直接调用 | **无关** |
| **普通用户转账** | 不用 | 不用（除非参与 MEV） |

```text
Bundler 路径（4337）：
  UserOp → Skandha → handleOps tx → TxPool → Validator 出块 → EntryPoint

Builder 路径（MEV）：
  Builder 服务 → SendBid → Validator/Miner 选最优 bid → 直接组装区块出块
```

本仓库中与 **Builder** 相关的代码示例：

- `miner/minerconfig/config.go` — `MevConfig`、`BuilderConfig`（Address + URL）
- `internal/ethapi/backend.go` — `AddBuilder` / `RemoveBuilder` / `SendBid`
- `miner/worker.go` — 出块时等待、选用 builder bid

**Builder 默认关闭**（`Mev.Enabled: false`），与是否部署 4337 Bundler **互不影响**。

> 口语里有时把 Bundler 的 Relayer 也叫「发交易的中继」，不要和 MEV **Builder** 混淆：前者服务 **UserOp**，后者服务 **区块竞价**。

---

## 12. 在 BOT 链上的实践要点

1. **必须先部署 EntryPoint**（及 Factory、Multicall3 等），再启动 Bundler  
   → 地址见 [开发链9688.md](./开发链9688.md)

2. **Bundler 配置** 须指向 BOT RPC 与链上 EntryPoint / Multicall 地址  
   → 模板 [skandha-config.dev.example.json](./skandha-config.dev.example.json)

3. **Relayer 要有 BOT 原生币**，且勿命中 RPC 黑名单 / NanoBlackList

4. **Validator 必须正常出块**，否则 UserOp 永不确认

5. **geth 无需任何 4337 补丁**；Bundler 是独立进程

Skandha 的安装与配置细节：[Skandha说明.md](./Skandha说明.md)、[总览与部署.md §5](./总览与部署.md#5-部署-bundlerskandha)。

---

## 13. 一句话总结

**Bundler 是 ERC-4337 中把 UserOp 变成链上 `handleOps` 交易的链下服务**；没有它，智能账户无法在主流程中上链执行。BOT 链通过自托管 **Skandha** 承担这一角色。

---

## 14. 参考

- [EIP-4337](https://eips.ethereum.org/EIPS/eip-4337)
- [Bundler 规范测试](https://github.com/eth-infinitism/bundler-spec-tests)
- [Skandha 介绍](./Skandha说明.md)
- [BOT 链 4337 部署指南](./总览与部署.md)
