# 多项目 Paymaster 接入指南

本文说明：**项目 A、项目 B 如何各自部署 Paymaster，并接入 BOT 链已有的 ERC-4337 基础设施**，为各自用户提供免 Gas 体验。

前置阅读：[支付-paymaster.md](./支付-paymaster.md) · [paymaster部署.md](./paymaster部署.md) · [Bundler说明.md](./Bundler说明.md)

---

## 1. 一句话结论

| 问题 | 答案 |
|------|------|
| 项目方能否自己当 Paymaster？ | **能** |
| A、B 是否各部署一份？ | **是**——各自合约、各自赞助池、各自规则 |
| 要不要改链 / 改 EntryPoint？ | **不用**——共用链上已有 EntryPoint + Bundler |
| 部署完是否人人免 Gas？ | **否**——只有拿到该项目赞助签名的 UserOp 才代付 |

```text
BOT 链公共基础设施（共用）
  ├─ EntryPoint（全链一份）
  ├─ Bundler / Skandha（链运营方提供）
  └─ Account Factory（可选共用）

项目 A（自有）                    项目 B（自有）
  ├─ Paymaster_A                    ├─ Paymaster_B
  ├─ verifyingSigner_A              ├─ verifyingSigner_B
  ├─ 赞助池 deposit_A               ├─ 赞助池 deposit_B
  ├─ 赞助 API_A                     ├─ 赞助 API_B
  └─ DApp_A                         └─ DApp_B
```

---

## 2. 架构：谁共用、谁独立

```mermaid
flowchart LR
  subgraph users [用户]
    UA[用户走 DApp A]
    UB[用户走 DApp B]
  end

  subgraph projects [项目方各自运营]
    APA[赞助 API A]
    APB[赞助 API B]
    PMA[Paymaster A]
    PMB[Paymaster B]
  end

  subgraph shared [BOT 链共用]
    B[Bundler Skandha]
    EP[EntryPoint]
  end

  UA --> APA
  UB --> APB
  APA -->|签名 paymasterAndData| UA
  APB -->|签名 paymasterAndData| UB
  UA -->|UserOp 带 PM_A| B
  UB -->|UserOp 带 PM_B| B
  B -->|handleOps| EP
  EP --> PMA
  EP --> PMB
```

| 组件 | A 与 B | 说明 |
|------|--------|------|
| **EntryPoint** | 共用 | 测试链 / 主网 canonical 地址见下表 |
| **Bundler** | 共用 | 提交 `eth_sendUserOperation`；不必为每个项目起一个 Bundler |
| **Paymaster 合约** | **各自一份** | 构造时都指向同一 EntryPoint |
| **赞助池（deposit）** | **各自充值** | A 的钱只付 A 批准的 UserOp |
| **verifyingSigner** | **各自一把** | 私钥隔离；样本合约 signer 为 immutable |
| **赞助 API / 风控** | **各自一套** | 白名单、额度、仅允许本 DApp 合约 |
| **DApp / SDK** | 各自 | UserOp 填入**本项目**的 Paymaster 地址与签名 |

### 链上公共地址（测试链 / 主网）

| 项 | 测试链（968） | 主网（677） |
|----|---------------|-------------|
| RPC | `https://rpc.bohr.life` | `https://rpc.botchain.ai` |
| EntryPoint v0.7 | `0x0000000071727De22E5E9d8BAf0edAc6f37da032` | 同左 |
| Bundler | `https://bundler.bohr.life/rpc/` | `https://bundler.botchain.ai/rpc/` |
| 浏览器 | `https://scan.bohr.life` | `https://scan.botchain.ai` |

> 开发链 9688 的 EntryPoint 地址不同，见 [开发链9688.md](./开发链9688.md)。项目方接入生产前请确认目标环境。

---

## 3. 场景：项目 A 与项目 B

假设：

- **项目 A**：DEX / Swap 产品，只赞助调用自家 Router 的 UserOp  
- **项目 B**：Vault / 质押产品，只赞助调用自家 Vault 的 UserOp  

两者互不共享赞助预算：用户在 A 免 Gas，**不会**自动消耗 B 的池子。

| | 项目 A | 项目 B |
|--|--------|--------|
| Paymaster | `Paymaster_A` | `Paymaster_B` |
| verifyingSigner | `Signer_A`（独立 EOA） | `Signer_B`（独立 EOA） |
| 赞助规则示例 | `callData` 目标 ∈ A 的 Router | `callData` 目标 ∈ B 的 Vault |
| 日限额示例 | 每用户 20 笔 / 日 | 每用户 5 笔 / 日 |
| 充值 | A 运营钱包 → `Paymaster_A.deposit()` | B 运营钱包 → `Paymaster_B.deposit()` |

用户侧：

```text
打开 DApp A → 向 API_A 要赞助签 → UserOp.paymaster = Paymaster_A → 扣 A 的池
打开 DApp B → 向 API_B 要赞助签 → UserOp.paymaster = Paymaster_B → 扣 B 的池
未填 Paymaster / 未获签名 → 仍用用户 Smart Account 自己的 deposit（与现在相同）
```

---

## 4. 单项目接入步骤（A、B 各做一遍）

推荐类型：**VerifyingPaymaster**（选型理由见 [paymaster部署.md](./paymaster部署.md)）。

### 4.1 准备

| 项 | 说明 |
|----|------|
| Deployer | 有 BOT 的 EOA；部署后一般为合约 `owner` |
| `verifyingSigner` | **单独** EOA，只给赞助 API 签名；勿与 Relayer / 用户私钥混用 |
| EntryPoint | 上表 canonical 地址 |
| 赞助预算 | 部署后充 **deposit**（真付用户 gas）+ **addStake**（Bundler 门槛） |

### 4.2 部署合约

以测试链为例（主网把 RPC 换成 `https://rpc.botchain.ai`）：

```bash
export BOT_RPC="https://rpc.bohr.life"
export DEPLOYER_PRIVATE_KEY="0x..."
export VERIFYING_SIGNER="0x..."   # 项目自己的 Signer 地址
export ENTRYPOINT="0x0000000071727De22E5E9d8BAf0edAc6f37da032"

cd account-abstraction

forge create contracts/samples/VerifyingPaymaster.sol:VerifyingPaymaster \
  --rpc-url "$BOT_RPC" \
  --private-key "$DEPLOYER_PRIVATE_KEY" \
  --constructor-args "$ENTRYPOINT" "$VERIFYING_SIGNER"
```

- 项目 A 得到 `PM_A=0xAaa…`  
- 项目 B **另跑一次**（换自己的 `VERIFYING_SIGNER` / Deployer），得到 `PM_B=0xBbb…`  

两条部署互不覆盖，地址自然不同。

### 4.3 充赞助池 + 质押

```bash
export PM="0x你的Paymaster地址"   # A 用 PM_A，B 用 PM_B

# 赞助池（金额按预算改）
cast send "$PM" "deposit()" \
  --value 10ether \
  --rpc-url "$BOT_RPC" \
  --private-key "$DEPLOYER_PRIVATE_KEY"

# Bundler 门槛（示例）
cast send "$PM" "addStake(uint32)" 86400 \
  --value 0.1ether \
  --rpc-url "$BOT_RPC" \
  --private-key "$DEPLOYER_PRIVATE_KEY"
```

核对：

```bash
cast call "$ENTRYPOINT" "balanceOf(address)(uint256)" "$PM" --rpc-url "$BOT_RPC"
```

### 4.4 上线本项目的赞助 API（必做）

只部署合约 **不等于** 用户免 Gas。每个项目需自建赞助服务：

```text
1. DApp 提交待赞助的 UserOp（及业务上下文）
2. API 校验：用户资格、目标合约白名单、日限额、池余额
3. hash = paymaster.getHash(userOp, validUntil, validAfter)
4. sig  = verifyingSigner.signMessage(hash)
5. 返回 paymasterAndData 给前端
```

`paymasterAndData` 布局（EntryPoint v0.7 / VerifyingPaymaster）：

```text
paymaster(20) || verificationGasLimit(16) || postOpGasLimit(16)
  || abi.encode(uint48 validUntil, uint48 validAfter) || signature
```

项目 A 的 API **只用** `Signer_A` 签、只填 `PM_A`；项目 B 同理。  
**禁止**把 A 的 signer 私钥交给 B，或让 B 的 DApp 默认填 `PM_A`。

### 4.5 DApp / SDK 接入

构造 UserOp 时：

1. `callData` = 本产品业务调用（经 Smart Account `execute`）  
2. 向**本项目**赞助 API 取 `paymasterAndData`  
3. Owner 对完整 UserOp 签名（身份授权，与赞助签分离）  
4. `eth_sendUserOperation` → 链公共 Bundler  

伪代码：

```ts
// 项目 A
const pmAndData = await sponsorApiA.sign(userOpPartial);
userOp.paymasterAndData = pmAndData; // 内含 PM_A
userOp.signature = await owner.sign(userOp);
await bundler.sendUserOperation(userOp, ENTRYPOINT);

// 项目 B —— 同一 Bundler / EntryPoint，不同 Paymaster
const pmAndDataB = await sponsorApiB.sign(userOpPartial);
userOp.paymasterAndData = pmAndDataB; // 内含 PM_B
```

### 4.6 Bundler 侧（通常可选）

| 问题 | 答案 |
|------|------|
| 要不要为 A/B 各起一个 Bundler？ | **不必**，共用即可 |
| 要不要把 Paymaster 登记进 Bundler 才能用？ | **一般不必须**；UserOp 自带 `paymasterAndData` 即可 |
| 白名单有什么用？ | 可选；写入后 Skandha 可放宽对该 PM 的 stake/opcode 检查 |

若链运营方配合，可将 A、B 的地址都写入 Skandha：

```json
"whitelistedEntities": {
  "paymaster": [
    "0xPaymaster_A",
    "0xPaymaster_B"
  ]
}
```

白名单 **不是** 业务赞助名单：写进 Bundler 不会让所有人免 Gas；谁免仍看各项目赞助 API。

---

## 5. A 与 B 对照一览

| 步骤 | 项目 A | 项目 B | 是否互相依赖 |
|------|--------|--------|--------------|
| 部署 VerifyingPaymaster | `PM_A` | `PM_B` | 否 |
| verifyingSigner | `Signer_A` | `Signer_B` | 否（必须隔离） |
| deposit / addStake | A 自充 | B 自充 | 否 |
| 赞助 API | API_A | API_B | 否 |
| EntryPoint | 共用 | 共用 | 是（链公共） |
| Bundler | 共用 | 共用 | 是（链公共） |
| 用户免 Gas 范围 | 仅 API_A 批准 | 仅 API_B 批准 | 否 |

钱怎么分：

```text
用户走 A → 扣 EntryPoint.balanceOf(PM_A)
用户走 B → 扣 EntryPoint.balanceOf(PM_B)
A 池空了 → 只影响 A 的免 Gas；B 不受影响
```

---

## 6. 安全与运维建议

| 项 | 建议 |
|----|------|
| Signer 隔离 | 每项目独立 `verifyingSigner`；样本合约 signer 不可变，换钥需重新部署 |
| 调用白名单 | 只赞助本 DApp 合约；拒绝任意 `callData` |
| 限额 | 单用户 / 单日 / 单笔 gas 上限；池低水位停签 |
| 禁止 AcceptAll | 勿把 `TestPaymasterAcceptAll` 部署到公网 |
| 监控 | 盯 `balanceOf(PM)`、异常刷量、Bundler 模拟失败率 |
| 责任边界 | 链方保 EntryPoint/Bundler 可用；**赞助预算与风控由项目方自负** |

---

## 7. 验收清单（每个项目各勾一份）

```text
[ ] 已确认目标链 EntryPoint / Bundler / RPC
[ ] 已部署本项目 VerifyingPaymaster（非 AcceptAll）
[ ] verifyingSigner 独立保管
[ ] deposit 已充 + addStake 已完成
[ ] 赞助 API：白名单 + 限额 + 签名 + 返回 paymasterAndData
[ ] DApp 构造 UserOp 填入本项目 PM，经公共 Bundler 上链成功
[ ] 未获签名的 UserOp 不会从本项目池扣费
[ ] 用另一项目的 PM 地址 / 签名会失败（隔离验证）
[ ] （可选）申请加入 Skandha whitelistedEntities.paymaster
[ ] 主网复刻前先在测试链跑通全链路
```

---

## 8. 常见问题

**Q: 链方要不要统一部署一个「官方 Paymaster」给所有项目用？**  
A: 可以做活动级公共赞助，但产品级免 Gas **更推荐各项目自建**——预算、规则、审计边界更清晰。

**Q: A 的用户能不能蹭 B 的 Paymaster？**  
A: 只有拿到 `Signer_B` 的合法 `paymasterAndData` 才能扣 B 的池。B 的 API 拒绝签名则不行。

**Q: 用户 Smart Account 要按项目各开一个吗？**  
A: **不必**。同一 Smart Account 可以今天走 A 的 PM、明天走 B 的 PM；取决于该笔 UserOp 填谁。

**Q: 只接 ERC-4337、不部署 Paymaster 可以吗？**  
A: 可以。Paymaster 可选；用户（或项目方）给 Smart Account `depositTo` 即可发 UserOp。

**Q: 详细部署命令与选型？**  
A: 见 [paymaster部署.md](./paymaster部署.md)；支付路径见 [支付-paymaster.md](./支付-paymaster.md)。

---

## 9. 一句话

**BOT 链提供共用的 EntryPoint + Bundler；项目 A、B 各自部署 Paymaster、各自充池、各自赞助 API，即可独立接入免 Gas，互不影响。**
