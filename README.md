# BOT 链 ERC-4337 文档

本仓库整理 [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)（账户抽象）在 **BOT 链**上的原理说明、部署步骤与实战文档。

ERC-4337 **无需修改链客户端**：用户通过 Smart Account 提交 UserOperation，由 Bundler 打包成普通交易，经 EntryPoint 合约统一校验并上链执行。

```text
Owner 签名 UserOp
    → Bundler（Skandha）
    → EntryPoint.handleOps
    → Smart Account 执行业务
    →（可选）Paymaster 代付 gas
```

---

## 推荐阅读顺序

| 角色 | 路径 |
|------|------|
| **快速了解** | [ERC-4337介绍](./ERC-4337介绍.md) → [核心概念](./核心概念.md) |
| **部署运维** | [总览与部署](./总览与部署.md) → [开发链9688](./开发链9688.md) → [Skandha说明](./Skandha说明.md) |
| **深入原理** | [智能账户详解](./智能账户详解.md) → [EntryPoint详解](./EntryPoint详解.md) → [Bundler说明](./Bundler说明.md) |
| **免 Gas / 产品** | [支付-paymaster](./支付-paymaster.md) → [paymaster部署](./paymaster部署.md) → [多项目Paymaster接入](./多项目Paymaster接入.md) → [BDEX无Gas交易](./BDEX无Gas交易.md) |

---

## 文档索引

### 入门与概念

| 文档 | 说明 |
|------|------|
| [ERC-4337介绍.md](./ERC-4337介绍.md) | 为什么需要账户抽象、ERC-4337 解决什么问题 |
| [核心概念.md](./核心概念.md) | UserOp 结构、组件角色、Gas 付费、Paymaster 赞助 |
| [智能账户详解.md](./智能账户详解.md) | Smart Account 验签与执行、`tx.from` vs `msg.sender` |
| [EntryPoint详解.md](./EntryPoint详解.md) | EntryPoint 调度、`handleOps`、deposit、源码走读 |

### 组件与基础设施

| 文档 | 说明 |
|------|------|
| [Bundler说明.md](./Bundler说明.md) | Bundler 角色、与节点 / EntryPoint 的关系、RPC |
| [Skandha说明.md](./Skandha说明.md) | BOT 链选用的 Bundler 实现、配置与部署 |
| [Multicall3部署.md](./Multicall3部署.md) | Multicall3 部署（Bundler / SDK 批量调用依赖） |

### 部署与链上地址

| 文档 | 说明 |
|------|------|
| [总览与部署.md](./总览与部署.md) | BOT 链完整架构与部署流程 |
| [开发链9688.md](./开发链9688.md) | 开发链（Chain ID `9688`）已部署合约地址速查 |

### Gas 支付与产品场景

| 文档 | 说明 |
|------|------|
| [支付-paymaster.md](./支付-paymaster.md) | 谁付 gas、有无 Paymaster 时的支付路径 |
| [paymaster部署.md](./paymaster部署.md) | Paymaster 选型、部署与上线注意点 |
| [多项目Paymaster接入.md](./多项目Paymaster接入.md) | 项目 A/B 各自部署 Paymaster 并接入链上 4337 |
| [BDEX无Gas交易.md](./BDEX无Gas交易.md) | 用户不持有 BOT 仍可通过 BDEX 完成 Swap |

---

## 核心组件一览

| 组件 | 作用 | 是否必须 |
|------|------|----------|
| **EntryPoint** | 链上总入口，校验并执行 UserOperation | 必须 |
| **Smart Account / Factory** | 用户智能账户及工厂合约 | 必须 |
| **Bundler（Skandha）** | 接收、模拟、打包 UserOp 并上链 | 必须 |
| **Paymaster** | 项目方代付 gas | 可选 |
| **Multicall3** | 批量 RPC / Bundler 依赖 | 建议部署 |

---

## 开发链速查（9688）

| 项 | 值 |
|----|-----|
| Chain ID | `9688`（`0x25d8`） |
| RPC | `https://rpc-dev.bohr.life` |
| EntryPoint v0.7 | `0x01c2b60E81ACF7648d000f3A68fab296eC411D0E` |
| SimpleAccountFactory | `0xe0fc3a04b0fC0125a1277ad620296928CEC3C195` |
| Multicall3 | `0x3Cf90Fff88Cb8688c11986fa7162a40d83d740aa` |

完整地址与部署交易见 [开发链9688.md](./开发链9688.md)。

---

## 相关规范

- [EIP-4337: Account Abstraction Using Alt Mempool](https://eips.ethereum.org/EIPS/eip-4337)
- [eth-infinitism/account-abstraction](https://github.com/eth-infinitism/account-abstraction)（EntryPoint v0.7）
- [etherspot/skandha](https://github.com/etherspot/skandha)（Bundler 实现）
