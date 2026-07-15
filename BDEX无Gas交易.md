# ERC-4337 无 Gas 使用 BDEX

本文说明：在 BOT 链上，用户如何 **不持有 BOT 作为 gas 费**，仍能通过 [BDEX](https://dex.botchain.ai)（BOT 链原生 DEX，Uniswap V3 架构）完成 Swap 等操作。

前置阅读：[智能账户详解.md](./智能账户详解.md) · [ERC-4337介绍.md](./ERC-4337介绍.md) · [核心概念.md](./核心概念.md) · [docs/测试链.md](../docs/测试链.md)

---

## 1. 先说清楚「无 Gas」指什么

| 用户需要 | 用户不需要（无 Gas 方案下） |
|----------|----------------------------|
| 用于 Swap 的 **代币**（如 BOT、USDT） | 钱包里专门留 **BOT 付矿工费** |
| 对 UserOp **签名授权**（Owner 私钥 / Passkey） | 自己发 `eth_sendRawTransaction` |
| 接受滑点、交易失败等业务风险 | 理解 EntryPoint / Bundler 内部细节 |

**无 Gas ≠ 免费 Swap。** 链上执行仍消耗算力，只是 **由 BDEX 项目方（或运营方）通过 Paymaster / 预充 deposit 代付**，用户侧不感知 gas 扣款。

---

## 2. 为什么普通方式用 BDEX 一定要 Gas

BDEX 前端（`dex.botchain.ai`）典型路径是 **EOA 钱包**：

```text
MetaMask / BO Wallet（EOA 模式）
  → 签名一笔 tx
  → to = SwapRouter / Universal Router
  → data = exactInputSingle / multicall
  → 从 EOA 余额扣 BOT gas
```

| 步骤 | 是否耗 gas |
|------|-----------|
| 首次 `approve` ERC20 | ✅ |
| `exactInputSingle` Swap | ✅ |
| 添加 / 移除流动性 | ✅ |

新用户若只有 USDT、没有 BOT，**第一步就会被 gas 挡住**——这是 DEX 拉新最常见痛点。

ERC-4337 的解法：**把「发交易」改成「发 UserOp」**，gas 从 **Smart Account 的 deposit** 或 **Paymaster 赞助池** 扣，而不是从用户 EOA 扣。

---

## 3. 目标架构：BDEX + 4337 无 Gas Swap

```mermaid
sequenceDiagram
    participant User as 用户 / BO Wallet
    participant FE as BDEX 前端
    participant Sponsor as BDEX 赞助 API
    participant Bundler as Skandha
    participant EP as EntryPoint
    participant SA as Smart Account
    participant PM as Paymaster
    participant DEX as BDEX SwapRouter

    User->>FE: 选 BOT→USDT，点 Swap
    FE->>FE: 构造 callData（approve + swap）
    FE->>Sponsor: 请求赞助（sender、callData、gas 上限）
    Sponsor->>Sponsor: 白名单校验（仅 BDEX 合约）
    Sponsor-->>FE: paymasterAndData 签名
    FE->>User: 签 UserOp
    User->>Bundler: eth_sendUserOperation
    Bundler->>EP: handleOps
    EP->>PM: validatePaymasterUserOp（代付 gas）
    EP->>SA: validateUserOp + execute
    SA->>DEX: exactInputSingle
    DEX-->>SA: 代币到账
```

与当前测试链 runop 的差别：

| | runop（TestCounter） | BDEX 无 Gas（目标产品） |
|--|---------------------|-------------------------|
| callData 目标 | TestCounter | **BDEX SwapRouter** |
| gas 谁出 | 单账户 `depositTo` | **Paymaster 赞助池** |
| 用户是否要 BOT | 测试账户已预充 deposit | **终端用户可零 BOT** |
| 链上状态 | 测试链已通 | **Paymaster + 赞助 API 待上线** |

---

## 4. 链上角色与分工

| 角色 | BDEX 无 Gas 场景中的职责 |
|------|-------------------------|
| **用户 Smart Account** | `sender`；持有 BOT/USDT；对 Router 发起 `approve` + `swap` |
| **Owner（EOA / Passkey）** | 签 UserOp，授权本次 Swap |
| **BDEX SwapRouter** | Uniswap V3  periphery，执行 `exactInputSingle` 等 |
| **Paymaster** | EntryPoint deposit 赞助池；校验赞助签名后代付 gas |
| **赞助 API** | 链下白名单：只允许调 BDEX 合约、限制额度与频率 |
| **Bundler** | `eth_sendUserOperation` → `handleOps` |
| **BDEX 运营钱包** | 给 Paymaster `depositTo` 充值 BOT，并监控余额 |

测试链已有组件见 [测试链.md](../docs/测试链.md)；**Paymaster 与 BDEX 赞助 API 尚未部署**。

---

## 5. 推荐方案：Paymaster + 合约白名单（生产路径）

这是 **可扩展、可风控** 的标准做法，适合「所有 BDEX 用户免 gas」或「活动期免 gas」。

### 5.1 部署清单

```text
1. EntryPoint v0.7          （测试链已有 canonical 地址）
2. SimpleAccountFactory     （测试链已有）
3. Bundler                  （测试链已有）
4. VerifyingPaymaster       （待部署）
5. BDEX Sponsor API         （待开发：签 paymasterAndData）
6. Paymaster 充值 BOT       （运营预算）
```

### 5.2 赞助 API 应校验什么（仅贴 BDEX，不贴全网）

| 校验项 | 示例 |
|--------|------|
| `sender` | 已登录用户 / 邀请码 / 每地址每日 N 次 |
| `callData` 目标 | 只允许 `execute` 到 **BDEX Router / PositionManager** 白名单地址 |
| `callData` 方法 | 只允许 `exactInputSingle`、`exactInput`、`multicall` 等 Swap 相关 selector |
| 禁止 | 任意 `execute(attacker, …)`、超大 `callGasLimit`、非 BDEX 合约 |
| 时间窗 | `validUntil` / `validAfter` 写入 `paymasterAndData` |
| 预算 | Paymaster deposit 低于阈值告警 / 停签 |

详见 [核心概念 §7 项目方补贴用户](./核心概念.md#7-项目方补贴用户paymaster)。

### 5.3 UserOp 里实际执行的 callData

Smart Account（SimpleAccount）对外入口是 `execute` / `executeBatch`。BDEX Swap 需编码为：

```text
SimpleAccount.execute(dest, value, func)
  dest = BDEX_SWAP_ROUTER
  value = 0
  func = exactInputSingle(ExactInputSingleParams{...})
```

**ERC20 卖出**（用 USDT 买 BOT）通常要先 **approve**，可一笔 UserOp 内批量：

```text
executeBatch(
  dest   = [USDT, BDEX_SWAP_ROUTER],
  value  = [0, 0],
  func   = [
    USDT.approve(router, amountIn),
    router.exactInputSingle(params)
  ]
)
```

`ExactInputSingleParams` 与 Uniswap V3 一致（BDEX 为 V3 fork）：

| 字段 | 含义 |
|------|------|
| `tokenIn` / `tokenOut` | 交易对代币地址 |
| `fee` | 池子费率 tier（500 / 3000 / 10000） |
| `recipient` | 收币地址，一般为 **Smart Account 自己** |
| `deadline` | 过期时间戳 |
| `amountIn` | 卖出数量 |
| `amountOutMinimum` | 最小收到量（滑点保护） |
| `sqrtPriceLimitX96` | 价格限制，常填 `0` |

> **BDEX 合约地址**（SwapRouter、Factory、常用 token）以 BDEX 部署文档 / 链上配置为准，填入前端与赞助 API 白名单。审计说明为 Uniswap V3 core + periphery 架构，见 [BDEX 审计报告](https://dex.botchain.ai/docs/Dex-Audit-Report.pdf)。

### 5.4 两道签名

| 签名 | 谁签 | 作用 |
|------|------|------|
| `signature` | 用户 Owner | 「我同意我的 Smart Account 执行这笔 Swap」 |
| `paymasterAndData` 内赞助签 | BDEX 赞助 API | 「BDEX 同意替这笔 UserOp 付 gas」 |

缺一不可：只有用户签、无赞助签 → 需 Smart Account 自己有 deposit；只有赞助签、用户不签 → 无法通过 `validateUserOp`。

### 5.5 首次使用：账户部署也可一并赞助

新用户 Smart Account 可能尚未上链，UserOp 需带 `initCode`（Factory 部署）。赞助 API 应：

1. 允许 `initCode` 非空，但 **仅允许官方 Factory 地址**
2. 将「部署 + approve + swap」合并进 **一条 UserOp**（或 `executeBatch`）
3. 用户 **仍只需签一次**

```text
UserOp
  initCode = Factory.createAccount(owner, salt)
  callData = executeBatch([...approve, swap...])
  paymaster = BDEX_PAYMASTER
  paymasterAndData = 赞助 API 签名
```

---

## 6. 备选方案对比

### 6.1 方案 A：Paymaster（推荐）

| 优点 | 缺点 |
|------|------|
| 用户零 BOT 即可 Swap | 需部署合约 + 赞助 API |
| 按规则补贴，可限额 | 赞助池会被刷，必须白名单 |
| 与 BO Wallet / SDK 标准集成 | 需持续充值 Paymaster |

### 6.2 方案 B：给每个用户 Smart Account `depositTo`

| 优点 | 缺点 |
|------|------|
| 实现快（测试链 runop 已验证） | 需 **按地址** 充值，难规模化 |
| 无需 Paymaster | 用户仍「间接」消耗项目方 BOT |
| 适合内测白名单 | 不适合「全员免 gas」 |

### 6.3 方案 C：TokenPaymaster（用 USDT 抵 gas）

account-abstraction 样本 **TokenPaymaster**：Swap 后从用户扣 ERC20 抵 gas。

| 优点 | 缺点 |
|------|------|
| 项目方不必纯送 gas | 用户需 **多持有一种可扣代币** |
| 适合「用稳定币付 gas」 | 需预言机 / 定价；集成重于 VerifyingPaymaster |

BDEX 若希望「完全不用 BOT」，优先 **方案 A**；若希望「从 Swap 里扣一点 USDT 当 gas」，可评估方案 C。

### 6.4 方案 D：BDEX 中继器（非标准 4337）

后端用中心化 relayer 代发 EOA tx —— **不是 ERC-4337**，托管与合规风险高，本文不展开。

---

## 7. 端到端流程（用户视角）

### 7.1 老用户（Smart Account 已部署）

```text
1. 打开 BDEX / BO Wallet，连接智能账户
2. 选择交易对、输入数量、确认滑点
3. 前端 eth_estimateUserOperationGas（Bundler）
4. 前端请求 BDEX 赞助 API → 拿到 paymasterAndData
5. 用户确认 → 签 UserOp
6. eth_sendUserOperation → Bundler
7. 轮询 eth_getUserOperationReceipt（注意 receiptLookupRange，见下）
8. 链上成功 → 余额更新
```

### 7.2 新用户（首次 Swap）

在 7.1 基础上增加：

```text
0. 根据 Owner 推导 Smart Account 地址（CREATE2）
1. UserOp 带 initCode 部署账户
2. 若用户仅有 USDT：同条 UserOp 内 approve + swap
3. gas 全部由 Paymaster 承担（含部署费）
```

用户 **全程不需要先买 BOT 付 gas**。

---

## 8. 前端 / SDK 集成要点

### 8.1 常量（测试链 4337，与 BDEX 合约分开配置）

```typescript
// 4337（测试链已部署）
const chainId = 968;
const entryPoint = "0x0000000071727De22E5E9d8BAf0edAc6f37da032";
const accountFactory = "0xBC88d6012b3bf8426C2851d3798cEB5257658332";
const bundlerUrl = "https://bundler.bohr.life/rpc/";
const publicRpc = "https://rpc.bohr.life";

// BDEX（以主网/当前环境部署为准，示例占位）
const BDEX_SWAP_ROUTER = "0x...";      // SwapRouter02 / V3 Router
const BDEX_QUOTER = "0x...";           // 报价
const TOKEN_BOT = "0x...";
const TOKEN_USDT = "0x...";
const BDEX_PAYMASTER = "0x...";        // 上线后填入
const SPONSOR_API = "https://api.bdex.../sponsor"; // 上线后填入
```

### 8.2 构造 Swap UserOp（逻辑步骤）

```typescript
// 1. 用 permissionless / viem 创建 Smart Account 客户端
// 2. 编码 router.exactInputSingle(params)
const swapCalldata = encodeFunctionData({
  abi: swapRouterAbi,
  functionName: "exactInputSingle",
  args: [params],
});

// 3. 如需 approve，用 executeBatch
const callData = encodeFunctionData({
  abi: simpleAccountAbi,
  functionName: "executeBatch",
  args: [
    [tokenUsdt, BDEX_SWAP_ROUTER],
    [0n, 0n],
    [approveCalldata, swapCalldata],
  ],
});

// 4. 组装 UserOp，向 Bundler 估算 gas
const gas = await bundlerClient.request({
  method: "eth_estimateUserOperationGas",
  params: [{ sender, nonce, callData, ... }, entryPoint],
});

// 5. 请求 BDEX 赞助 API
const { paymaster, paymasterData, paymasterVerificationGasLimit, paymasterPostOpGasLimit } =
  await fetch(SPONSOR_API, { method: "POST", body: JSON.stringify({ userOp: partialUserOp }) }).then(r => r.json());

// 6. 用户签 UserOp + 填入 paymaster 字段
// 7. eth_sendUserOperation
```

### 8.3 报价仍走链 RPC

Swap 前 **报价、池子流动性、allowance 查询** 用 `https://rpc.bohr.life` 的 `eth_call` 即可；**只有提交 UserOp** 走 Bundler。

### 8.4 查回执注意

Bundler `receiptLookupRange` 默认 **1024 块**（约 30–40 分钟）。超时后 `eth_getUserOperationReceipt` 可能为 `null`，但交易仍在链上。可用 `eth_getUserOperationByHash` 拿 `transactionHash` 再查链 RPC。运维应 **调大 receiptLookupRange** 或配置区块浏览器 API。

---

## 9. BDEX 运营侧：赞助池与风控

### 9.1 资金

```solidity
// 运营钱包向 Paymaster 充值赞助池
entryPoint.depositTo(BDEX_PAYMASTER, { value: amount });
```

监控：

| 指标 | 动作 |
|------|------|
| Paymaster deposit 余额 | 低于阈值告警、自动停签 |
| 单日赞助笔数 / 金额 | 超限熔断 |
| 单笔 `actualGasUsed` | 发现异常 selector 拉黑 |

### 9.2 白名单示例（赞助 API 伪代码）

```typescript
const ALLOWED_TARGETS = new Set([
  BDEX_SWAP_ROUTER,
  BDEX_POSITION_MANAGER,
  TOKEN_BOT, TOKEN_USDT, // approve 目标
]);

const ALLOWED_SELECTORS = new Set([
  "0xb61d27f6", // execute(address,uint256,bytes)
  "0x18dfb3c7", // executeBatch(...)
  // router: exactInputSingle, exactInput, multicall ...
]);

function validateSponsorRequest(userOp) {
  decodeExecuteCalls(userOp.callData).forEach(({ target, selector }) => {
    if (!ALLOWED_TARGETS.has(target)) throw new Error("target not allowed");
    if (!ALLOWED_SELECTORS.has(selector)) throw new Error("selector not allowed");
  });
  checkRateLimit(userOp.sender);
  checkGasLimits(userOp);
}
```

### 9.3 不能做的事

- 把 `verifyingSigner` 私钥放进前端
- 无限制给所有 `callData` 签名
- 忽略 `initCode` 校验（攻击者可部署恶意账户合约）

---

## 10. 与 BO Wallet / BDEX 前端的关系

| 组件 | 建议职责 |
|------|----------|
| **BO Wallet** | 管理 Owner 密钥；创建 / 恢复 Smart Account；签 UserOp |
| **BDEX 前端** | 报价、构造 approve+swap；调赞助 API；发 Bundler |
| **BDEX 后端** | 赞助 API、风控、Paymaster 充值与监控 |
| **Bundler** | 链上已有 Skandha，BDEX 共用生态 Bundler 或独立实例 |

EOA 模式可保留给 **自带 BOT 的高级用户**；「无 Gas Swap」走 **Smart Account + Paymaster** 并行入口。

---

## 11. 测试与上线 Checklist

### 11.1 测试链（968）当前可做

- [x] EntryPoint + Factory + Bundler
- [x] runop 证明 Smart Account → 合约调用 通路
- [ ] 部署 VerifyingPaymaster
- [ ] 用 **TestCounter 或 mock Router** 模拟白名单赞助
- [ ] BDEX 主网 Router 地址联调（若测试链有 BDEX 测试部署）

### 11.2 上线前必须

- [ ] Paymaster 审计 / 配置 `verifyingSigner` HSM
- [ ] 赞助 API 压测与防刷
- [ ] Paymaster deposit 充值流程与告警
- [ ] 前端错误态：赞助拒签、滑点失败、Bundler AA21（deposit 不足）
- [ ] `receiptLookupRange` 与区块浏览器兜底
- [ ] 文档公布 BDEX 合约地址与 Paymaster 地址

### 11.3 验收标准

```text
测试账户 Smart Account BOT 余额 = 0
EntryPoint deposit（sender）= 0
Paymaster deposit > 0
用户仅持有 USDT
→ 完成一笔 BDEX Swap
→ UserOperationEvent success = true
→ 用户收到 BOT，全程未持有 gas 代币
```

---

## 12. 常见问题

### Q: 无 Gas Swap 是否等于 0 手续费？

不是。链上 gas 由 **项目方赞助池** 支付；BDEX 仍可能有 **交易手续费 / 池子 fee**（Uniswap V3 的 `fee` tier），与 gas 无关。

### Q: 用户能否用 EOA 直连 BDEX 又无 Gas？

不能。EOA 路径必须由 EOA 余额付 gas。无 Gas 必须走 **4337 Smart Account + 代付**。

### Q: 只部署 Paymaster 不部署赞助 API 可以吗？

不行。开放 Paymaster 会被刷爆；必须有 **链下签名校验**（见 VerifyingPaymaster 设计）。

### Q: approve 要单独一笔吗？

不必。`executeBatch` 可把 `approve` + `swap` 合成 **一条 UserOp**，用户只签一次，gas 只付一笔（由 Paymaster 承担）。

### Q: 测试链现在能免 Gas 测 BDEX 吗？

4337 通路已通，但 **Paymaster 未部署**；目前只能用 `depositTo` 给指定测试 Smart Account 充值模拟，**不能**对全员免 gas。见 [测试链 Gas 现状](../docs/测试链.md#gas-付费与补贴现状)。

---

## 13. 相关文档

| 文档 | 内容 |
|------|------|
| [ERC-4337介绍.md](./ERC-4337介绍.md) | 4337 背景与价值 |
| [核心概念.md](./核心概念.md) | UserOp、Gas、Paymaster 详解 |
| [docs/用户使用指南.md](../docs/用户使用指南.md) | Bundler RPC、SDK |
| [docs/测试链.md](../docs/测试链.md) | 合约地址与补贴现状 |
| [BDEX 审计报告](https://dex.botchain.ai/docs/Dex-Audit-Report.pdf) | Router / Pool 架构 |
