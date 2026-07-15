# Gas 支付与 Paymaster

说明 ERC-4337 路径下 **谁付 gas、如何付、部署 Paymaster 后会不会人人免 gas**。  
链上现状见 [docs/测试链.md](../docs/测试链.md)、[docs/主网.md](../docs/主网.md)；BDEX 产品路径见 [BDEX无Gas交易.md](./BDEX无Gas交易.md)。

---

## 1. 先分清三笔「钱」

一笔 UserOp 上链时，至少牵涉三类支付：

| 角色 | 付什么 | 说明 |
|------|--------|------|
| **Relayer（Bundler 背后的 EOA）** | 原生币付 **交易外层 gas** | 发 `handleOps` 这笔 EOA 交易；Bundler 运营方承担，从 EntryPoint 再结算补偿 |
| **Gas 代付方** | Smart Account 的 **deposit**，或 **Paymaster 赞助池** | 真正覆盖 UserOp 执行成本的那一笔 |
| **用户** | Owner 签名；可选自己补 deposit | 身份授权；**不是** MetaMask 那笔普通 `tx.from` 扣款 |

没有 Paymaster 时：**代付方 = 该 Smart Account 自己在 EntryPoint 的预存**。  
有 Paymaster 且签名通过时：**代付方 = Paymaster 合约在 EntryPoint 的预存**。

---

## 2. 现在（未部署 Paymaster）用户如何支付？

### 测试链 / 主网现状

| 项 | 状态 |
|----|------|
| Paymaster | **未部署** |
| UserOp 里 `paymaster` | 为空（`0x0`） |
| Gas 从哪扣 | 该 **Smart Account** 在 EntryPoint 的 **`balanceOf(account)`（deposit）** |
| 全网免 gas | **不支持** |

### 钱怎么流动

```text
1. 某人先给 Smart Account 充 deposit
   entryPoint.depositTo(smartAccount, { value: X BOT })

2. 用户发 UserOp（paymaster 为空）
3. Bundler Relayer 发 handleOps（Relayer 先垫外层 gas）
4. EntryPoint 从 smartAccount 的 deposit 扣 actualGasCost
5. Relayer / beneficiary 从 EntryPoint 结算拿到补偿
```

### 谁在付？

| 场景 | 实际出钱的人 | 用户侧感受 |
|------|--------------|------------|
| 用户自己 `depositTo` 自己的账户 | **用户**（或给账户灌 BOT 的人） | 账户要有预存；可零原生余额发 UserOp，但 **deposit 会减少** |
| 项目方对**指定**账户 `depositTo`（如 runop） | **项目方**，仅该账户 | 像「内测充值」，**不是**全网免 gas |
| 没有任何 deposit | — | UserOp 失败（常见 `AA21 didn't pay prefund`） |

### 和「用户钱包付 gas」的区别

| | 普通 EOA 交易 | 当前 4337（无 Paymaster） |
|--|---------------|---------------------------|
| 扣款账户 | `tx.from`（EOA）余额 | Smart Account 的 EntryPoint **deposit** |
| MetaMask 弹窗 | 会显示从 EOA 扣 gas | 用户主要签 UserOp；EOA 可不持足够 BOT |
| 是否「免费」 | 否 | **否**——只是扣款入口从 EOA 换成了 deposit |

一句话：**现在用户（或其赞助人）通过「给 Smart Account 预存 deposit」来支付 gas，不是「链自动免 gas」。**

---

## 3. 部署 Paymaster 之后：谁来支付？

以推荐的 **VerifyingPaymaster** 为例。

### 钱怎么流动

```text
1. 运营方给 Paymaster 充赞助池
   paymaster.deposit() 或 entryPoint.depositTo(paymaster)

2. 用户构造 UserOp，向赞助 API 要签名
3. API 校验规则 → 用 verifyingSigner 签名 → 填入 paymasterAndData
4. Bundler 打包 handleOps
5. EntryPoint 调用 Paymaster.validatePaymasterUserOp
6. 签名通过 → 从 **Paymaster 的 deposit** 扣 gas
7. 用户 Smart Account 自己的 deposit 可不被用到
```

### 谁在付？

| 角色 | 职责 |
|------|------|
| **项目方 / 运营钱包** | 持续向 Paymaster **充 BOT**；这是真实赞助预算 |
| **Paymaster 合约** | 链上「代付账户」：钱从它的 EntryPoint deposit 扣 |
| **赞助 API（verifyingSigner）** | 决定 **这笔 UserOp 能不能走赞助**（白名单、额度、有效期） |
| **用户** | 仍要签 UserOp（证明是本人账户操作）；**通常不再为 gas 掏 BOT**（若整笔被赞助） |
| **Bundler Relayer** | 仍先发外层交易；不负责业务「免不免 gas」 |

一句话：**部署 Paymaster 后，通过赞助校验的 UserOp，由项目方充进 Paymaster 的钱支付 gas；用户免的是 gas 负担，不是「链上零成本」。**

---

## 4. 谁都能免 gas 吗？

**默认不能。**「部署了 Paymaster」≠「全网任意人免 gas」。

能否免 gas，取决于 **这笔 UserOp 有没有拿到合法赞助**：

| 条件 | 结果 |
|------|------|
| UserOp **没有**填 `paymaster` / `paymasterAndData` | 仍走 Smart Account 自己的 deposit（和现在一样） |
| 填了 Paymaster，但 **赞助 API 拒绝签名** | 代付失败；Bundler / 链上校验不过 |
| 填了，且 **verifyingSigner 签过** | 从 Paymaster 赞助池扣 → **该笔**免用户 gas |
| Paymaster 是 **AcceptAll / 无鉴权开放签** | 理论上谁都能蹭 → **赞助池极易被刷空** |

### VerifyingPaymaster 的可控点

链上只校验：**赞助签名是否来自 `verifyingSigner`**，以及 `validUntil` / `validAfter`。  
**给谁免、免多少、对哪些合约**，由链下赞助 API 决定，例如：

- 仅 BDEX Router / 白名单合约的 `callData`
- 仅活动用户 / 已 KYC / 新用户 N 笔
- 单用户每日上限、单笔 gas 上限
- deposit 低于阈值时停签

### Bundler 白名单 ≠ 人人免 gas

Skandha 的 `whitelistedEntities.paymaster` 只影响 Bundler **是否放宽对 Paymaster 的 stake / opcode 检查**。  
**不能**替代赞助 API 的业务策略，也不会让未拿到签名的用户自动免 gas。

### 三种「补贴」对比

| 方式 | 谁出钱 | 范围 | 适合 |
|------|--------|------|------|
| **账户 `depositTo`** | 充值人（用户或项目方） | **仅该 Smart Account** | 联调、内测名单 |
| **VerifyingPaymaster + 赞助 API** | 项目方 → Paymaster 池 | **API 批准的 UserOp** | 产品免 gas / 活动 |
| **无鉴权 Paymaster** | 项目方 → 池 | **几乎任何人** | 仅本地测试；生产禁止 |

---

## 5. 直接回答常见问题

**Q: 现在用户怎么付 gas？**  
A: 给自己的 Smart Account 在 EntryPoint 充 **deposit**；UserOp 不带 Paymaster，从该 deposit 扣。

**Q: 现在是项目方在给所有人免 gas 吗？**  
A: **不是。** 项目方若只对个别测试账户 `depositTo`，只补贴那些账户。

**Q: 部署 Paymaster 后谁付？**  
A: **项目方/运营** 充进 Paymaster 的 BOT；校验通过后从该池扣。

**Q: 部署后是不是谁都能免 gas？**  
A: **不是。** 只有拿到赞助签名（或走你们允许的规则）的 UserOp 才免；没规则等于开放刷池。

**Q: Relayer / Bundler 是不是在替用户付？**  
A: Relayer 垫的是外层交易；真正给用户「免感」的是 **Account deposit 或 Paymaster deposit**。Bundler 本身不是业务赞助方。

**Q: 用户完全不用持 BOT 吗？**  
A:  
- 无 Paymaster：账户要有 deposit（通常得有人灌 BOT）。  
- 有 Paymaster 且整笔赞助：终端用户可 **零 BOT 体验**，但项目方必须持续充池。

---

## 6. 部署 Paymaster 最小闭环（备忘）

1. 部署 `VerifyingPaymaster(entryPoint, verifyingSigner)`  
2. `deposit` 充赞助池 + `addStake`（Bundler 门槛）  
3. 上线赞助 API：鉴权 → `getHash` → 签名 → 返回 `paymasterAndData`  
4. DApp 构造 UserOp 时带上 Paymaster 字段  
5. （可选）Skandha 配置 paymaster 白名单  
6. 监控池余额与刷量；规则收紧优先于盲目加钱  

合约与命令细节见仓库公开文档与 [BDEX无Gas交易.md](./BDEX无Gas交易.md)；当前链上 **尚未完成** 上述闭环。

---

## 7. 一句话对照

| 阶段 | 谁付 gas | 用户免 gas？ |
|------|----------|--------------|
| **现在** | Smart Account 的 EntryPoint deposit | 否（除非别人定向给它充了 deposit） |
| **上线 VerifyingPaymaster 后** | Paymaster 赞助池（项目方充的） | **仅赞助 API 批准的 UserOp**，不是全网自动免 |
| **开放无鉴权** | 仍是赞助池，但任意人可耗尽 | 「好像人人免」= 预算很快归零 |
