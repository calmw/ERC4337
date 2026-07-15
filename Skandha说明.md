# Skandha 介绍

[Skandha](https://github.com/etherspot/skandha) 是 **Bundler 的一种开源实现**。Bundler 在 ERC-4337 中的通用角色见 **[Bundler说明.md](./Bundler说明.md)**。

本文介绍 Skandha 本身的特点，以及如何在 **BOT 链**上部署使用。

相关文档：

- [Bundler 是什么](./Bundler说明.md)
- [ERC-4337 部署指南](./总览与部署.md)
- [开发链合约地址](./开发链9688.md)
- [Skandha 开发链配置模板](./skandha-config.dev.example.json)

---

## 1. 是什么

**Skandha** 是由 [Etherspot](https://etherspot.io/) 维护的开源 **ERC-4337 Bundler** 实现，使用 TypeScript 编写，模块化、面向开发者自托管部署。

| 项 | 说明 |
|----|------|
| 仓库 | <https://github.com/etherspot/skandha> |
| 协议 | MIT |
| 语言 | TypeScript（运行时常用 Bun） |
| 默认 RPC 端口 | `14337`（路径 `/rpc/`） |
| 官方文档 | <https://etherspot.fyi/skandha> |

### 版本与 EntryPoint 对应关系

| Skandha 分支 | EntryPoint 版本 | 说明 |
|--------------|-----------------|------|
| `releases/v0.6` | v0.6 | `0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789` |
| **`releases/v0.7`** | **v0.7** | 主网 canonical `0x0000000071727De22E5E9d8BAf0edAc6f37da032`；**BOT dev 链**见 [开发链9688.md](./开发链9688.md) |
| `master` (v3) | v0.8 | 较新版本 |

> BOT 链当前部署 EntryPoint **v0.7**，应使用 Skandha **`releases/v0.7`** 分支。

---

## 2. 在 ERC-4337 中的位置

Bundler 的协议级职责（接收、校验、mempool、打包、上链）见 **[Bundler说明.md](./Bundler说明.md)**。下图以 Skandha 为例展示与 BOT 链的交互：

```mermaid
flowchart LR
    subgraph 链下
        DApp[DApp / SDK]
        SA[Smart Account]
        B[Skandha Bundler]
    end
    subgraph 链上
        RPC[BOT RPC / geth]
        EP[EntryPoint]
        SC[目标合约]
    end

    DApp -->|构造并签名 UserOp| SA
    DApp -->|eth_sendUserOperation| B
    B -->|eth_call 模拟验证| RPC
    B -->|eth_sendRawTransaction| RPC
    RPC -->|handleOps 交易| EP
    EP -->|执行 UserOp| SC
```

### Skandha 具体负责什么

| 阶段 | Skandha 行为 |
|------|----------------|
| **接收** | 暴露 Bundler JSON-RPC（如 `eth_sendUserOperation`），接收 DApp / 钱包提交的 UserOp |
| **校验** | 按 ERC-4337 规则模拟执行（opcode 限制、gas、签名、Paymaster 等） |
| **内存池** | 维护本地 UserOp mempool（v0.7 为单节点 mempool，**无 P2P 共享 mempool**） |
| **打包** | 将多条 UserOp 合并为一笔 **`handleOps`** 普通交易 |
| **上链** | 用配置的 **Relayer EOA** 私钥签名并 `eth_sendRawTransaction` 到 BOT RPC |
| **查询** | 提供 `eth_getUserOperationByHash`、`eth_getUserOperationReceipt`、`eth_estimateUserOperationGas` 等 |

**一句话：Skandha = ERC-4337 的「区块构建者 + RPC 网关」**，把 UserOp 翻译成链能理解的普通交易。

### 与链上其他组件的分工

| 组件 | 部署位置 | 职责 |
|------|----------|------|
| **Smart Account** | 链上合约 | 用户逻辑账户，验证 UserOp 签名 |
| **EntryPoint** | 链上合约 | 统一入口，执行 `handleOps` |
| **Account Factory** | 链上合约 | 首次使用时部署 Smart Account |
| **Paymaster** | 链上合约（可选） | 代付 Gas |
| **Skandha Bundler** | **链下服务** | 接收、验证、打包、提交 UserOp |
| **BOT geth** | 链节点 | 接收 `handleOps` 交易、出块、执行 EVM |

---

## 3. 与 BOT geth 的关系

| 对比 | BOT geth | Skandha |
|------|----------|---------|
| 是否改客户端 | 否 | 独立进程，无需 fork geth |
| 提供的 RPC | 标准 Ethereum JSON-RPC | **Bundler 扩展 RPC**（4337 专用） |
| 是否出块 | Validator 出块 | 不出块，只发交易 |
| 是否消耗 Gas | 执行合约 | Relayer EOA **支付** `handleOps` 的 Gas |

典型部署拓扑：

```text
用户 / DApp
    │
    ├─► Skandha :14337/rpc/     （eth_sendUserOperation）
    │
    └─► BOT RPC :8545           （eth_call、读链状态）

Skandha ──eth_sendRawTransaction──► BOT RPC ──► TxPool ──► Validator 出块
```

Skandha 的 `rpcEndpoint` 指向 BOT 链 RPC（如 `https://rpc-dev.bohr.life`），**只读模拟 + 发交易**，不替代共识节点。

---

## 4. 核心概念

### 4.1 Relayer（中继账户）

- Bundler 用于发送 `handleOps` 交易的 **EOA**
- 在 `config.json` 的 `relayers` 中配置 **私钥**（可多个，负载分担）
- 须持有足够 **BOT 原生代币** 支付 Gas，且出价 ≥ 节点 `miner.gasprice`

### 4.2 Beneficiary（受益人）

- EntryPoint 将部分 Gas 费用转给 `beneficiary`
- 未配置时默认使用 Relayer 地址

### 4.3 EntryPoint

- Skandha 只处理 `config.json` 中 `entryPoints` 列表内的合约
- BOT 开发链：`0x01c2b60E81ACF7648d000f3A68fab296eC411D0E`（见 [开发链9688.md](./开发链9688.md)）

### 4.4 Multicall3

- Skandha 内部批量 `eth_call` 时使用
- BOT 开发链实际地址：`0x3Cf90Fff88Cb8688c11986fa7162a40d83d740aa`（见 [开发链9688.md](./开发链9688.md)）

---

## 5. 提供的 RPC 接口（常用）

Skandha 在标准 JSON-RPC 之上实现 [ERC-4337 Bundler RPC](https://eips.ethereum.org/EIPS/eip-4337#rpc-methods-eth-namespace)：

| 方法 | 用途 |
|------|------|
| `eth_sendUserOperation` | 提交 UserOp |
| `eth_estimateUserOperationGas` | 估算 UserOp 各阶段 gas |
| `eth_getUserOperationByHash` | 按 hash 查询 UserOp |
| `eth_getUserOperationReceipt` | 查询 UserOp 执行回执 |
| `eth_supportedEntryPoints` | 返回支持的 EntryPoint 列表 |
| `eth_chainId` | 链 ID |

> 这些接口 **BOT geth 不提供**，必须由 Skandha（或其他 Bundler）单独部署。

验证 Bundler 是否就绪：

```bash
curl -s -X POST http://localhost:14337/rpc/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_supportedEntryPoints","params":[]}'
```

---

## 6. 运行模式

### 6.1 standalone（常用）

单机运行，自带 UserOp mempool 与打包逻辑：

```bash
./skandha standalone
# 默认 http://localhost:14337/rpc/
```

### 6.2 Docker

```bash
docker build -t bot-skandha .
docker run -d -p 14337:14337 \
  -v "$(pwd)/config.json:/usr/app/config.json:ro" \
  bot-skandha standalone
```

### 6.3 常用 CLI 选项

| 选项 | 说明 |
|------|------|
| `--unsafeMode` | 跳过部分 opcode / stake 校验（仅开发调试） |
| `--redirectRpc` | 将部分 eth_* 请求转发到底层 RPC |
| `--executor.bundlingMode auto\|manual` | 自动 / 手动打包 |
| `--metrics.enable true` | 开启 Prometheus 指标 |

---

## 7. 配置文件

Skandha v0.7 **`standalone` 模式**使用**顶层扁平** `config.json`（与仓库 [config.json.default](https://github.com/etherspot/skandha/blob/releases/v0.7/config.json.default) 一致）。链 ID 启动时通过 `rpcEndpoint` 调用 `eth_chainId` 自动探测。

**BOT 开发链模板**：[skandha-config.dev.example.json](./skandha-config.dev.example.json)

**实际运行时修改的文件**：Skandha 克隆目录内的 **`config.json`**（勿将私钥提交 Git）。

也可通过环境变量覆盖（优先级更高），例如：

```bash
export SKANDHA_RPC="https://rpc-dev.bohr.life"
export SKANDHA_RELAYERS="0x你的Relayer私钥"
export SKANDHA_ENTRYPOINTS="0x01c2b60E81ACF7648d000f3A68fab296eC411D0E"
```

### 常见启动错误

| 日志 | 原因 | 处理 |
|------|------|------|
| `Could not fetch chain id` | `config.json` 用了 `networks: {...}` 嵌套格式，或 `rpcEndpoint` 为空/不可达 | 改为扁平格式；容器内 `curl -X POST ... eth_chainId` 验证 RPC |
| 进程 `Exited (0)` 且无后续日志 | standalone 在 chain id 失败时只打 ERROR 后正常退出 | 同上，修正 config 后重启 |
| Relayer 相关错误 | `relayers` 仍为占位符或私钥格式不对 | 填入 `0x` 开头 64 位 hex，对应 EOA 需有足够 BOT |

---

## 8. 在 BOT 链上的部署要点

1. **先部署链上合约**：EntryPoint、SimpleAccountFactory、Multicall3（见 [README](./总览与部署.md)）
2. **再部署 Skandha**：指向 BOT RPC 与上述合约地址
3. **Relayer 充值**：开发链原生代币 + gas 价满足节点最低要求
4. **Validator 须出块**：Bundler 只提交交易，不出块则 UserOp 永不确认
5. **RPC 黑名单**：Relayer 地址勿被 RPC 层静默拦截
6. **v0.7 无 P2P mempool**：每个 Skandha 实例独立 mempool，生产可多实例 + 负载均衡，但 **不** 像 v0.6 那样共享 P2P 池

---

## 9. 与其他 Bundler 的对比（简述）

| 实现 | 特点 |
|------|------|
| **Skandha** | TypeScript、Etherspot 生态、文档较全、Docker 友好 |
| [eth-infinitism/bundler](https://github.com/eth-infinitism/bundler) | 官方参考实现（Go） |
| [stackup-bundler](https://github.com/stackup-wallet/stackup-bundler) | 另一常用开源 Bundler |
| Pimlico / Alchemy 等 | 托管 Bundler 服务，自建链需自托管 |

BOT 链为私链 / 测试链，通常 **自托管 Skandha** 即可。

---

## 10. 限制与注意事项

| 项 | 说明 |
|----|------|
| 开发活跃度 | 官方标注 *under active development*，生产需自行测试 |
| EntryPoint v0.7 | **暂无** P2P 共享 mempool（README 明确说明） |
| 安全 | `relayers` 私钥等同热钱包，需限制访问与余额监控 |
| Gas | BOT 链 `baseFee = 0`，Bundler 需正确估算 priority fee |
| Multicall 地址 | 须与链上实际部署一致，开发链 **非** canonical `0xcA11…` |

---

## 11. 参考链接

- Skandha 仓库：<https://github.com/etherspot/skandha>
- Skandha 文档：<https://etherspot.fyi/skandha>
- 安装指南：<https://etherspot.fyi/skandha/installation>
- 配置说明：<https://etherspot.fyi/skandha/config>
- EIP-4337：<https://eips.ethereum.org/EIPS/eip-4337>
- BOT 链 Skandha 部署步骤：[总览与部署.md §5](./总览与部署.md#5-部署-bundlerskandha)
