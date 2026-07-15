# Paymaster 选型与部署

BOT 测试链 / 主网 **目前都未部署 Paymaster**。本文说明：有哪几种、该选哪一种、如何部署与上线。  
支付角色见 [支付-paymaster.md](./支付-paymaster.md)；BDEX 产品场景见 [BDEX无Gas交易.md](./BDEX无Gas交易.md)。

---

## 1. 现状

| 环境 | Chain ID | EntryPoint | Paymaster |
|------|----------|------------|-----------|
| 测试链 | `968` | `0x0000000071727De22E5E9d8BAf0edAc6f37da032` | ❌ 未部署 |
| 主网 | `677` | 同左（canonical） | ❌ 未部署 |

本仓库 `account-abstraction/deploy/` **没有** Paymaster Hardhat 部署脚本，需 `forge create` / 自写部署脚本 / Hardhat 控制台部署。  
合约源码在 `account-abstraction/contracts/`。

---

## 2. Paymaster 分好几种？如何选？

### 本仓库里有的

| 类型 | 路径 | 机制 | 适合 | 不适合 |
|------|------|------|------|--------|
| **VerifyingPaymaster** | `samples/VerifyingPaymaster.sol` | 链下 signer 签名批准代付 | **项目方免 gas / 活动赞助**（推荐） | — |
| **TokenPaymaster** | `samples/TokenPaymaster.sol` | 用户用 ERC20 抵 gas（需 Uniswap + Oracle） | 「用 USDT 等付 gas」 | BOT 链尚缺完整定价生态时首发 |
| **LegacyTokenPaymaster** | `samples/LegacyTokenPaymaster.sol` | 旧版代币付费样例 | 仅参考 | 生产 |
| **TestPaymasterAcceptAll** 等 | `contracts/test/*` | 几乎无条件代付 | 本地单测 | **测试链/主网生产** |

### 怎么选（决策）

```text
目标是「用户不持 BOT 也能做某 DApp」？
  ├─ 项目方预算赞助（免 gas / 限量活动）
  │     → 选 VerifyingPaymaster + 链下赞助 API
  │
  ├─ 用户用某 ERC20（如 USDT）抵 gas
  │     → TokenPaymaster（需 WETH/USDT、Uniswap、价格源）
  │
  └─ 仅给几个测试账户临时通
        → 不必上 Paymaster，用 entryPoint.depositTo(账户) 即可
```

### BOT 链首发结论

**部署 `VerifyingPaymaster`。**

理由：

1. 对应产品诉求「项目方补贴 / 免感知 gas」  
2. 构造简单：只需 EntryPoint + verifyingSigner  
3. 风控在链下（白名单、额度），不依赖 DEX 预言机  
4. TokenPaymaster 在 BOT 上还要额外基础设施，后续再评估  

**不要**把 `TestPaymasterAcceptAll` 部署到测试链对外服务——等于开放赞助池。

---

## 3. VerifyingPaymaster：部署前准备

| 项 | 说明 |
|----|------|
| Deployer | 有 BOT 的 EOA，部署后是合约 `owner` |
| `verifyingSigner` | **单独** EOA，只给赞助 API 签名用；私钥勿与 Relayer / 用户混用 |
| EntryPoint | `0x0000000071727De22E5E9d8BAf0edAc6f37da032` |
| 赞助预算 | 部署后要充 **deposit**（真付用户 gas）+ **addStake**（Bundler 门槛） |
| 赞助 API | 本仓库**没有**；必须自建，否则链上合约 alone 无法「按规则免 gas」 |

构造函数：

```solidity
constructor(IEntryPoint _entryPoint, address _verifyingSigner)
```

---

## 4. 部署步骤（测试链示例）

### 4.1 环境变量

```bash
export BOT_RPC="https://rpc.bohr.life"          # 主网改为 https://rpc.botchain.ai
export DEPLOYER_PRIVATE_KEY="0x..."
export VERIFYING_SIGNER="0x..."                 # 赞助签名人地址（公钥）
export ENTRYPOINT="0x0000000071727De22E5E9d8BAf0edAc6f37da032"
```

### 4.2 方式 A：Foundry `forge create`

在仓库已装 forge、能编 `account-abstraction` 合约时：

```bash
cd account-abstraction

forge create contracts/samples/VerifyingPaymaster.sol:VerifyingPaymaster \
  --rpc-url "$BOT_RPC" \
  --private-key "$DEPLOYER_PRIVATE_KEY" \
  --constructor-args "$ENTRYPOINT" "$VERIFYING_SIGNER"
```

记下输出的 **Deployed to: 0x…**，下文记为 `$PM`。

> 若 forge 编不过（依赖/编译器差异），用方式 B。

### 4.3 方式 B：Hardhat 一次性脚本

本仓库暂无 tag，可临时写脚本（勿提交私钥）：

```typescript
// scripts/deploy-verifying-paymaster.ts
import { ethers } from "hardhat";

async function main() {
  const entryPoint = process.env.ENTRYPOINT!;
  const verifyingSigner = process.env.VERIFYING_SIGNER!;
  const Factory = await ethers.getContractFactory("VerifyingPaymaster");
  const pm = await Factory.deploy(entryPoint, verifyingSigner);
  await pm.deployed();
  console.log("VerifyingPaymaster:", pm.address);
}

main();
```

```bash
cd account-abstraction
export ENTRYPOINT VERIFYING_SIGNER DEPLOYER_PRIVATE_KEY BOT_RPC
yarn hardhat run scripts/deploy-verifying-paymaster.ts --network bot
# 主网：--network bot-mainnet（需 master 分支 hardhat 配置）
```

也可在 Hardhat console 里用 `VerifyingPaymaster__factory` 部署（与单测相同）。

### 4.4 充赞助池 + 质押（必须）

```bash
export PM="0x部署得到的地址"

# 赞助池：项目方真正付 gas 的钱（金额按预算改）
cast send "$PM" "deposit()" \
  --value 10ether \
  --rpc-url "$BOT_RPC" \
  --private-key "$DEPLOYER_PRIVATE_KEY"

# 等价：entryPoint.depositTo(pm)
# cast send "$ENTRYPOINT" "depositTo(address)" "$PM" --value 10ether ...

# 质押：Bundler 对 Paymaster 的门槛（示例：0.1 BOT，解锁延迟 86400 秒）
cast send "$PM" "addStake(uint32)" 86400 \
  --value 0.1ether \
  --rpc-url "$BOT_RPC" \
  --private-key "$DEPLOYER_PRIVATE_KEY"
```

核对：

```bash
cast call "$ENTRYPOINT" "balanceOf(address)(uint256)" "$PM" --rpc-url "$BOT_RPC"
cast call "$ENTRYPOINT" "getDepositInfo(address)((uint256,bool,uint112,uint32,uint48))" "$PM" --rpc-url "$BOT_RPC"
```

| 字段 | 含义 |
|------|------|
| `balanceOf(PM)` / deposit | **赞助池**——给用户代付的钱 |
| stake | Bundler 信任门槛，不是代付给用户的 gas |

### 4.5 浏览器验证源码（建议）

BOT 浏览器为 Blockscout：

- 测试链：`https://scan.bohr.life`
- 主网：`https://scan.botchain.ai`

```bash
# 示例：hardhat verify 需先配置 customChains，见公开文档「验证合约」说明
# 或浏览器页手动 Verify，编译器与部署参数一致（0.8.23）
```

---

## 5. 部署之后还缺什么？（完整可用）

只完成第 4 节 = **链上有代付合约**，**还不能**让用户「点一下免 gas」。还需：

### 5.1 链下赞助 API（必做）

| 步骤 | 说明 |
|------|------|
| 1 | 收 UserOp（未填签名的中间态）+ 业务上下文（用户、目标合约） |
| 2 | 校验白名单 / 额度 / callData 目标 |
| 3 | `hash = paymaster.getHash(userOp, validUntil, validAfter)` |
| 4 | `sig = verifyingSigner.signMessage(hash)` |
| 5 | 拼 `paymasterAndData` 返回前端 |

`paymasterAndData` 布局（v0.7 VerifyingPaymaster）：

```text
paymaster(20) || verificationGasLimit(16) || postOpGasLimit(16)
  || abi.encode(uint48 validUntil, uint48 validAfter) || signature
```

参考单测：`account-abstraction/test/verifying_paymaster.test.ts`。

### 5.2 DApp / SDK

构造 UserOp 时填入：

- Paymaster 地址  
- API 返回的 `paymasterAndData`  
- 用户 Owner 对 UserOp 的签名（身份；与赞助签分离）

### 5.3 要不要配置到 Bundler？

**一般不必须把 Paymaster 地址写进 Bundler 才能用。**

| 问题 | 答案 |
|------|------|
| Bundler 是否要「登记」Paymaster 才代付？ | **否。** UserOp 自带 `paymasterAndData`；Bundler 按 EntryPoint 规则模拟验证即可 |
| Bundler 必须配置的是什么？ | **`entryPoints`**（已有 canonical EntryPoint），不是 Paymaster |
| 白名单要不要配？ | **可选**，推荐自己运营的 PM 加上 |

Skandha 官方说明：`whitelistedEntities` 里的地址会 **跳过 stake 与 opcode 校验**：

```json
"whitelistedEntities": {
  "paymaster": ["0x你的VerifyingPaymaster"],
  "account": [],
  "factory": []
}
```

#### 两种路径对比

| 配置 | 能否用 VerifyingPaymaster | 说明 |
|------|--------------------------|------|
| **不写白名单** | ✅ 可以 | Paymaster 须满足 Bundler `minStake` / `minUnstakeDelay`（故部署后要 `addStake`） |
| **写入白名单** | ✅ 可以 | 信任你的 PM，放宽 stake/opcode 检查；调试更省事 |

注意：

1. **白名单 ≠ 业务赞助名单**：写进 Bundler 不会让所有人免 gas；谁免仍看赞助 API 签不签。  
2. **不要**把 Paymaster 地址填到 `entryPoints`。  
3. Skandha 里的 `paymasterSigner` 是另一回事（Bundler 侧赞助签名私钥，可选），**不是**「注册你刚部署的 VerifyingPaymaster 合约地址」的必填项。  
4. 改完 `config.json` 后需 **重启 Skandha** 才生效。

**实操建议**：项目方自有 VerifyingPaymaster → 完成 `deposit` + `addStake` 后，**建议**加入 `whitelistedEntities.paymaster`；链下赞助 API 与 DApp 才是真正「接上免 gas」的必选项。

### 5.4 运维

- 监控 `balanceOf(PM)`，低水位告警 / 停签  
- 限额与合约白名单防刷  
- `verifyingSigner` 私钥隔离、可轮换（轮换需部署新 PM 或改逻辑；样本合约 signer 为 immutable，**换 signer = 重新部署**）

---

## 6. 部署后：谁免 gas？

| 问题 | 答案 |
|------|------|
| 部署完是不是人人免 gas？ | **否**。只有拿到赞助签名的 UserOp 才从 PM 池扣 |
| 没填 Paymaster 的 UserOp？ | 仍扣 Smart Account 自己的 deposit |
| 开放无鉴权签 / AcceptAll？ | 近似人人可蹭 → 池子被刷空 |

详见 [支付-paymaster.md](./支付-paymaster.md) §4。

---

## 7. TokenPaymaster 何时再考虑？

适合「用户有 USDT、不想持 BOT，愿意用代币抵 gas」。

需要至少：

- 指定 ERC20  
- Wrapped native（WBOT 类）  
- Uniswap V3 SwapRouter  
- Token / Native 价格 Oracle  
- 较复杂的 config 结构体

BOT 链若 DEX / 预言机未就绪，**首发不要选 TokenPaymaster**。业务形态是「运营送 gas」时选 Verifying 即可。

---

## 8. 主网 vs 测试链

| 项 | 测试链 | 主网 |
|----|--------|------|
| RPC | `https://rpc.bohr.life` | `https://rpc.botchain.ai` |
| Hardhat network | `bot` | `bot-mainnet` |
| EntryPoint | 相同 canonical | 相同 |
| Bundler | `https://bundler.bohr.life/rpc/` | `https://bundler.botchain.ai/rpc/` |
| 建议 | 先测 VerifyingPaymaster 全链路 | 测通后再部署与充值 |

两套环境各自独立部署、各自充池；地址一般**不会**因 CREATE2 自动对齐（普通 `forge create` / Hardhat deploy 无固定 salt 时地址不同）。

---

## 9. 检查清单

```text
[ ] 选定 VerifyingPaymaster（非 Token / 非 TestAcceptAll）
[ ] 准备独立 verifyingSigner
[ ] 部署到测试链并记录地址
[ ] deposit 充值 + addStake
[ ] 赞助 API 上线（白名单 + 限额 + 签名）
[ ] DApp 填 paymasterAndData，经 Bundler 跑通一笔
[ ] 监控赞助池；确认「未批准的 UserOp 不会免 gas」
[ ] （可选）Skandha whitelistedEntities.paymaster
[ ] 主网复刻部署与充值
```

---

## 10. 一句话

- **分几种**：赞助型（Verifying）、代币抵扣型（Token）、测试型（AcceptAll 等）。  
- **BOT 该部署哪一种**：**VerifyingPaymaster**。  
- **如何部署**：部署合约 → deposit + stake → **必须**再上赞助 API → DApp 接入；只部署合约不等于用户免 gas。
