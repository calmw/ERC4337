# EntryPoint 详解

本文专门解释 ERC-4337 中的 **EntryPoint** 合约：它是什么、在链路里处于什么位置、内部如何校验与执行 UserOperation。

相关文档：[ERC-4337介绍.md](./ERC-4337介绍.md) · [智能账户详解.md](./智能账户详解.md) · [核心概念.md](./核心概念.md) · [Bundler说明.md](./Bundler说明.md)

源码走读见 [§16 EntryPoint.sol 源码走读](#16-entrypointsol-源码走读)（`account-abstraction/contracts/core/EntryPoint.sol`）。

---

## 1. 一句话

**EntryPoint = 每条链上只需部署一份的「4337 总调度合约」。**

所有 UserOperation 最终都必须经过它的 `handleOps`（或 `handleAggregatedOps`）才能上链执行。Bundler 发的那笔普通交易，`to` 就是它。

---

## 2. 在架构里的位置

```text
DApp / SDK
    ↓ eth_sendUserOperation
Bundler（Skandha）
    ↓ eth_sendRawTransaction
    tx.to = EntryPoint
    tx.data = handleOps([userOp…], beneficiary)
EntryPoint                    ← 本文主角
    ├─ validateUserOp → Smart Account
    ├─ validatePaymasterUserOp → Paymaster（可选）
    ├─ call(callData) → Smart Account.execute → 目标合约
    └─ 扣 gas、发事件、给 beneficiary 转账
```

| 组件 | 与 EntryPoint 的关系 |
|------|---------------------|
| **Bundler** | 链下收 UserOp，打包后 **调用** EntryPoint |
| **Smart Account** | EntryPoint **调用** 其 `validateUserOp` 与 `execute` |
| **Paymaster** | EntryPoint **可选调用** 其赞助逻辑 |
| **Factory** | 通过 `initCode` 由 EntryPoint 触发 **首次部署** Smart Account（代理 + 共享实现，见 [智能账户详解 §6](./智能账户详解.md#6-simpleaccount-源码走读测试链实现)） |
| **geth / 节点** | 只执行到 EntryPoint 的 `handleOps`，**不认识** UserOp 格式 |

EntryPoint **不替代** Smart Account 做业务逻辑，也 **不替代** Bundler 打包；它是链上 **唯一合法的执行入口**。

---

## 3. BOT 测试链部署信息

| 项 | 值 |
|----|-----|
| 版本 | EntryPoint **v0.7** |
| 地址 | `0x0000000071727De22E5E9d8BAf0edAc6f37da032` |
| 类型 | **Canonical 地址**（与以太坊主网相同） |
| 部署交易 | `0x327e6d4dda995b72a9b257a32885180eb2f75c79b99b8a3eab9f5d7c085c0105` |

SDK、Bundler、区块浏览器可用同一地址跨链配置（只要该链已部署）。

验证：

```bash
cast code 0x0000000071727De22E5E9d8BAf0edAc6f37da032 --rpc-url https://rpc.bohr.life
# 期望：非 0x
```

---

## 4. EntryPoint 负责什么

### 4.1 核心职责

| 职责 | 说明 |
|------|------|
| **统一入口** | 所有 UserOp 只能经 `handleOps` 执行 |
| **账户校验** | 调 Smart Account 的 `validateUserOp`（验签、nonce、prefund） |
| **Paymaster 校验** | 若有 `paymaster`，调 `validatePaymasterUserOp` |
| **部署账户** | `initCode` 非空时，通过 Factory 创建 Smart Account |
| **执行业务** | 把 `userOp.callData` **call 进** Smart Account |
| **Nonce 管理** | 链上维护每个 `sender` 的 nonce，防重放 |
| **Deposit 记账** | `deposits[address]` 存 BOT，用于扣 gas |
| **结算 gas** | 预扣 prefund → 按实际用量扣 `actualGasCost` → 退余额 |
| **补偿 Bundler** | 把收集到的费用转给 `beneficiary` |
| **发事件** | `UserOperationEvent`、`AccountDeployed` 等 |

### 4.2 它不负责什么

| 不负责 | 谁负责 |
|--------|--------|
| 接收 UserOp RPC | **Bundler** |
| 构造 / 签 UserOp | **DApp + Owner** |
| 业务合约逻辑（Swap 等） | **目标合约**（经 Smart Account 调用） |
| 决定赞助谁 | **Paymaster + 链下赞助 API** |
| 修改链客户端 | 不需要 |

---

## 5. 合约组成（v0.7）

EntryPoint 继承多个模块，一条链 **单例** 部署：

| 模块 | 作用 |
|------|------|
| **EntryPoint** | `handleOps`、校验与执行主流程 |
| **StakeManager** | `depositTo` / `withdrawTo`；Paymaster **质押**（stake） |
| **NonceManager** | `getNonce`、`nonceSequenceNumber` 映射 |
| **SenderCreator** | 解析 `initCode`、CREATE2 部署 Smart Account |
| **ReentrancyGuard** | 防重入 |

常用对外方法：

| 方法 | 谁调用 | 作用 |
|------|--------|------|
| `handleOps(ops, beneficiary)` | Bundler Relayer | 批量处理 UserOp |
| `depositTo(account)` | 任何人 | 给某地址充 gas 押金 |
| `withdrawTo(withdrawAddress, amount)` | 账户 Owner 等 | 取出 deposit |
| `getUserOpHash(userOp)` | 链下 / Bundler | 计算 UserOp 哈希 |
| `getNonce(sender, key)` | SDK | 读下一可用 nonce |
| `balanceOf(account)` | 运维 / DApp | 查 deposit 余额 |

---

## 6. `handleOps` 工作流程

Bundler 提交的 calldata 核心是：

```solidity
handleOps(PackedUserOperation[] calldata ops, address payable beneficiary)
```

### 6.1 两阶段：先全部校验，再全部执行

```mermaid
sequenceDiagram
    participant R as Relayer
    participant EP as EntryPoint
    participant SA as Smart Account
    participant PM as Paymaster
    participant B as beneficiary

    R->>EP: handleOps(ops, beneficiary)

    loop 每条 UserOp（阶段 1）
        EP->>EP: initCode 部署（若需要）
        EP->>SA: validateUserOp
        opt 有 Paymaster
            EP->>PM: validatePaymasterUserOp
        end
        EP->>EP: 冻结 prefund（deposit）
    end

    EP->>EP: emit BeforeExecution

    loop 每条 UserOp（阶段 2）
        EP->>SA: call(userOp.callData)
        SA->>SA: execute → 目标合约
        EP->>EP: 结算 actualGasCost，emit UserOperationEvent
    end

    EP->>B: _compensate(collected)
```

**为什么分两阶段？**  
同一笔 `handleOps` 里可打包 **多条** UserOp。先统一校验，避免「前几条执行了、后一条校验失败」导致状态不一致。

### 6.2 阶段 1：Validation（`_validatePrepayment`）

对每条 UserOp：

1. **解析** `sender`、`paymaster`、gas 限额等  
2. **`initCode` 非空** → 调 Factory 部署 Smart Account（发 `AccountDeployed`）  
3. **计算 `requiredPrefund`**（最大可能 gas 费）  
4. **调 Smart Account**：`validateUserOp(userOp, userOpHash, missingAccountFunds)`  
   - 验 Owner 签名  
   - 必要时从账户合约余额补 prefund 到 EntryPoint  
5. **若有 Paymaster** → `validatePaymasterUserOp`  
6. **从 deposit 冻结 prefund**（sender 或 paymaster 的 deposit）  
7. **校验并递增 nonce**

失败则整批或该条失败（报错如 `AA21`、`AA23` 等），UserOp **不会进入执行阶段**。

### 6.3 阶段 2：Execution（`_executeUserOp` → `innerHandleOp`）

校验全部通过后：

```solidity
// innerHandleOp 核心：把 callData 打进 Smart Account
Exec.call(mUserOp.sender, 0, callData, callGasLimit);
```

- `callData` 通常是 `execute(dest, value, func)` 或 `executeBatch`  
- Smart Account 内部再 `call` 目标合约（BDEX、TestCounter…）  
- 执行成功或 revert 都会 **结算 gas**，并 `emit UserOperationEvent`

执行失败（`success: false`）时，UserOp 仍可能上链，且 **仍扣部分 gas**；`UserOperationRevertReason` 事件可带 revert 原因。

### 6.4 结算与 `beneficiary`

```text
每条 UserOp 产生 actualGasCost
    ↓
handleOps 末尾 sum → collected
    ↓
_compensate(beneficiary, collected)
```

| 参数 | 典型值 | 含义 |
|------|--------|------|
| `beneficiary` | Relayer 地址 | 收回用户/Paymaster 出的 gas 费 |
| `collected` | 本批 UserOp 的 `actualGasCost` 之和 | 从 deposit 扣下、转给 beneficiary 的 BOT |

Relayer 先垫 `handleOps` 的 tx gas，再通过 `beneficiary` 从 EntryPoint 拿回 `collected`。详见 [核心概念 §6](./核心概念.md#6-bundler-与-gas-付费详解)。

---

## 7. Deposit（押金）机制

EntryPoint 通过 **StakeManager** 维护：

```solidity
mapping(address => DepositInfo) public deposits;
```

| 操作 | 说明 |
|------|------|
| `depositTo(addr)` | 任何人可给 `addr` 充 BOT；常用于 Smart Account 或 Paymaster |
| `balanceOf(addr)` | 查询 `addr` 在 EntryPoint 的 deposit |
| `withdrawTo(to, amount)` | `addr` 自己取出（须满足权限） |

**扣费时机：**

```text
Validation：冻结 prefund（≤ requiredPrefund）
Execution 后：扣 actualGasCost，退还 prefund 剩余部分
```

无 Paymaster 且 `deposits[sender] < prefund` → **`AA21 didn't pay prefund`**，Bundler 模拟即失败。

runop 测试：`depositTo(0xa118…, 0.05 BOT)` 即给 Smart Account 充押金。

---

## 8. Nonce 管理

Nonce 由 **EntryPoint 链上统一记账**，不是 geth 的 EOA nonce。

```solidity
// 每个 sender 可按 key 分序列（高 192 bit = key，低 64 bit = 序号）
mapping(address => mapping(uint192 => uint256)) nonceSequenceNumber;
```

| 概念 | 说明 |
|------|------|
| `getNonce(sender, 0)` | SDK 构造 UserOp 时读取下一 nonce |
| 递增时机 | Validation 通过后 `_validateAndUpdateNonce` |
| 防重放 | 同一 nonce 不能用两次 |

SimpleAccount 默认用 key=`0` 的递增序列（与 runop nonce 4→5 一致）。

---

## 9. `userOpHash` 怎么算

链下签名、Bundler 查询都依赖 **UserOp Hash**：

```solidity
userOpHash = keccak256(abi.encode(userOp.hash(), address(entryPoint), block.chainid))
```

| 项 | 含义 |
|----|------|
| `userOp.hash()` | UserOp 各字段（含 `callData`，**不含** `signature`）的打包哈希 |
| 绑定 EntryPoint | 换链 / 换 EntryPoint 地址则 hash 变 |
| 绑定 chainId | 防跨链重放 |

Owner 签的是 `userOpHash`（再包一层 `eth_sign`）；Paymaster 赞助签另算一套（见 VerifyingPaymaster）。

---

## 10. 链上事件

### 10.1 `UserOperationEvent`（最重要）

```solidity
event UserOperationEvent(
    bytes32 indexed userOpHash,
    address indexed sender,
    address indexed paymaster,
    uint256 nonce,
    bool success,
    uint256 actualGasCost,
    uint256 actualGasUsed
);
```

| 字段 | 用途 |
|------|------|
| `userOpHash` | `eth_getUserOperationReceipt` 查询键 |
| `sender` | Smart Account 地址 |
| `success` | 业务 `callData` 是否执行成功 |
| `actualGasCost` | 从 deposit 实际扣除的 wei |
| `actualGasUsed` | 消耗 gas 单位 |

topic0（v0.7）：`0x49628fd1471006c1482da88028e9ce4dbb080b815c9b0344d39e5a8e6ec1419f`

### 10.2 其他常见事件

| 事件 | 何时 |
|------|------|
| `AccountDeployed` | `initCode` 首次部署 Smart Account |
| `UserOperationRevertReason` | 执行 revert 且带原因 |
| `Deposited` | `depositTo` 充值 |
| `Withdrawn` | 取出 deposit |
| `BeforeExecution` | 校验全过、开始执行批处理 |

Bundler 用 `eth_getLogs` 扫这些事件做回执与索引。

---

## 11. 常见错误码（AAxx）

Bundler 模拟或链上执行失败时常见：

| 代码 | 含义 | 常见原因 |
|------|------|----------|
| **AA21** | didn't pay prefund | Smart Account deposit 不足且无 Paymaster |
| **AA23** | validateUserOp reverted | 验签失败、账户逻辑 revert |
| **AA24** | signature error | 签名无效 |
| **AA25** | invalid account nonce | UserOp nonce 与链上不一致 |
| **AA22** | expired or not due | 时间窗 validationData 不满足 |
| **AA20** | account not deployed | 无 initCode 但账户未部署 |
| **AA90** | invalid beneficiary | `handleOps` 的 beneficiary 为零地址 |
| **AA91** | failed send to beneficiary | 给 beneficiary 转账失败 |

---

## 12. EntryPoint 与 Smart Account / Bundler 的分工

```text
┌─────────────┐     handleOps      ┌──────────────┐    validateUserOp     ┌───────────────┐
│   Bundler   │ ─────────────────► │  EntryPoint  │ ────────────────────► │ Smart Account │
│  (链下)     │                    │   (链上)     │    call(callData)     │   (链上)      │
└─────────────┘                    └──────────────┘ ────────────────────► └───────┬───────┘
                                                                                  │ execute
                                                                                  ▼
                                                                          ┌───────────────┐
                                                                          │ BDEX / 业务   │
                                                                          └───────────────┘
```

| 问题 | 答案 |
|------|------|
| EntryPoint 会直接调 BDEX 吗？ | **不会**，只调 `sender`（Smart Account） |
| EntryPoint 会验 Owner 签名吗？ | **间接会**，调 Smart Account 的 `validateUserOp` |
| 用户能和 EntryPoint 直接交互吗？ | 一般 **不**；用户走 Bundler。可直接 `depositTo` 充值 |
| 一笔 `handleOps` 能带几条 UserOp？ | 多条，Bundler 批量打包 |
| `tx.from` 是 EntryPoint 吗？ | **否**，`tx.to` 是 EntryPoint，`tx.from` 是 Relayer |

`tx.from` / `msg.sender` 分层说明见 [智能账户详解 §1.1](./智能账户详解.md#11-txfrom-与-msgsender到底谁是发起者)。

---

## 13. 与 Paymaster 的交互

有 Paymaster 时，Validation 多一步：

```text
validatePaymasterUserOp → 赞助签名校验
prefund 从 Paymaster 的 deposit 冻结（而非 sender）
```

Execution 后若 Paymaster 有 `postOp`，EntryPoint 会回调；SimpleAccount + VerifyingPaymaster 场景下 postOp 常为空。

**EntryPoint 只负责按规则扣款与调度，不决定「给谁赞助」**——策略在 Paymaster 合约 + 链下 API。

---

## 14. 模拟与估算

Bundler 在收 UserOp 前会 **链上模拟**（`eth_call` 到 EntryPoint 模拟合约或 `simulateValidation` / `simulateHandleOp`），检查：

- 签名、nonce、deposit、opcode 限制  
- 预估 `verificationGasLimit`、`callGasLimit`、`preVerificationGas`  

DApp 侧常用：

```text
eth_estimateUserOperationGas  → Bundler RPC
```

EntryPoint 本身不提供 JSON-RPC；模拟由 Bundler 调链上 EntryPoint 相关接口完成。

---

## 15. 常见问题

### Q: 每条链都要部署 EntryPoint 吗？

要。但 v0.7 推荐 **canonical 确定性地址**，与主网相同，便于 SDK 复用。BOT 测试链已部署在该地址。

### Q: 能否绕过 EntryPoint 执行 UserOp？

不能。Bundler 若直接 call Smart Account，不经过 EntryPoint，则 **不算** 标准 4337 路径，也无法用公共 Bundler / deposit 结算。

### Q: EntryPoint 升级怎么办？

v0.7 EntryPoint **不可升级**；新版本需新地址 + 生态迁移。Smart Account 内 `entryPoint` 在 SimpleAccount 中为 **immutable**。

### Q: 如何查某 Smart Account 还能不能发 UserOp？

```bash
cast call 0x0000000071727De22E5E9d8BAf0edAc6f37da032 \
  "balanceOf(address)(uint256)" 0xa1180a06d391C3D87C1f52Da7A381dC293A83660 \
  --rpc-url https://rpc.bohr.life
```

deposit 过低会 AA21；nonce 用 `getNonce(sender, 0)` 查询。

### Q: EntryPoint 和 Factory 的区别？

| | EntryPoint | SimpleAccountFactory |
|--|-----------|---------------------|
| 数量 | 每链 **1 个** | 每链 **1 个**（可多个工厂类型） |
| 作用 | 执行 UserOp | **仅** CREATE2 部署 Smart Account |
| 调用方 | Bundler `handleOps` | EntryPoint 解析 `initCode` 时内部调用 |

---

## 16. EntryPoint.sol 源码走读

本文档前文是概念与流程；本节对照本仓库  
`account-abstraction/contracts/core/EntryPoint.sol`（v0.7）说明 **关键函数在代码里具体做什么**。

相关继承：`StakeManager`（deposit）、`NonceManager`（nonce）、内嵌 `SenderCreator`（部署账户）。

---

### 16.1 合约声明

```27:31:account-abstraction/contracts/core/EntryPoint.sol
contract EntryPoint is IEntryPoint, StakeManager, NonceManager, ReentrancyGuard, ERC165 {

    using UserOperationLib for PackedUserOperation;

    SenderCreator private immutable _senderCreator = new SenderCreator();
```

| 项 | 含义 |
|----|------|
| **单例** | 注释写明每条链只需一个实例 |
| **StakeManager** | `deposits` 映射、`depositTo` / `balanceOf` |
| **NonceManager** | `getNonce`、`_validateAndUpdateNonce` |
| **SenderCreator** | 解析 `initCode` 调 Factory，immutable 部署一次 |
| **ReentrancyGuard** | `handleOps` 带 `nonReentrant` |

---

### 16.2 对外入口：`handleOps`

```174:205:account-abstraction/contracts/core/EntryPoint.sol
    function handleOps(
        PackedUserOperation[] calldata ops,
        address payable beneficiary
    ) public nonReentrant {
        // ...
        for (uint256 i = 0; i < opslen; i++) {
            (validationData, pmValidationData) = _validatePrepayment(i, ops[i], opInfos[i]);
            _validateAccountAndPaymasterValidationData(...);
        }
        emit BeforeExecution();
        for (uint256 i = 0; i < opslen; i++) {
            collected += _executeUserOp(i, ops[i], opInfos[i]);
        }
        _compensate(beneficiary, collected);
    }
```

| 步骤 | 代码 |
|------|------|
| 阶段 1 | 循环 `_validatePrepayment` + 检查 validationData（签名/时间窗） |
| 分界 | `emit BeforeExecution()` |
| 阶段 2 | 循环 `_executeUserOp` |
| 收尾 | `_compensate(beneficiary, collected)` 把本批 gas 费转给 Bundler |

另有 `handleAggregatedOps`：支持 **签名聚合器（Aggregator）** 批量验签，BOT 测试链 runop 未用到。

---

### 16.3 内存结构体

```285:304:account-abstraction/contracts/core/EntryPoint.sol
    struct MemoryUserOp { address sender; uint256 nonce; ... address paymaster; ... }
    struct UserOpInfo {
        MemoryUserOp mUserOp;
        bytes32 userOpHash;
        uint256 prefund;
        uint256 contextOffset;
        uint256 preOpGas;
    }
```

| 字段 | 作用 |
|------|------|
| `mUserOp` | 从 `PackedUserOperation` 解包后的静态字段（不含 callData/signature） |
| `userOpHash` | `getUserOpHash(userOp)`，用于事件与验签 |
| `prefund` | Validation 时冻结的 BOT 上限 |
| `contextOffset` | Paymaster 返回的 `context` 在内存中的位置 |
| `preOpGas` | Validation + 部署账户等已消耗的 gas（结算时计入） |

---

### 16.4 Validation 总控：`_validatePrepayment`

```616:674:account-abstraction/contracts/core/EntryPoint.sol
    function _validatePrepayment(...) internal returns (...) {
        _copyUserOpToMemory(userOp, mUserOp);
        outOpInfo.userOpHash = getUserOpHash(userOp);
        uint256 requiredPreFund = _getRequiredPrefund(mUserOp);
        validationData = _validateAccountPrepayment(...);
        if (!_validateAndUpdateNonce(mUserOp.sender, mUserOp.nonce)) { ... AA25 ... }
        if (mUserOp.paymaster != address(0)) {
            (context, paymasterValidationData) = _validatePaymasterPrepayment(...);
        }
        outOpInfo.prefund = requiredPreFund;
        outOpInfo.preOpGas = preGas - gasleft() + userOp.preVerificationGas;
    }
```

**prefund 公式**（`_getRequiredPrefund`）：

```solidity
requiredGas = verificationGasLimit + callGasLimit
            + paymasterVerificationGasLimit + paymasterPostOpGasLimit
            + preVerificationGas;
requiredPrefund = requiredGas * maxFeePerGas;
```

即：按 UserOp 申报的 **各阶段 gas 上限之和 × maxFeePerGas** 先冻一笔最大值。

---

### 16.5 部署账户：`_createSenderIfNeeded`

```422:447:account-abstraction/contracts/core/EntryPoint.sol
    function _createSenderIfNeeded(...) internal {
        if (initCode.length != 0) {
            if (sender.code.length != 0) revert ... "AA10 sender already constructed";
            address sender1 = senderCreator().createSender{gas: verificationGasLimit}(initCode);
            if (sender1 != sender) revert ... "AA14 initCode must return sender";
            emit AccountDeployed(userOpHash, sender, factory, paymaster);
        }
    }
```

| 检查 | 错误码 |
|------|--------|
| 已有 code 还带 initCode | AA10 |
| Factory 返回地址 ≠ `userOp.sender` | AA14 |
| 部署后无 code | AA15 |

`initCode` 前 20 字节 = Factory 地址，后面 = `createAccount(owner, salt)` 等 calldata。  
链下可用 `getSenderAddress(initCode)` **模拟** 反事实地址（通过 revert 返回地址）。

---

### 16.6 账户校验：`_validateAccountPrepayment`

```465:507:account-abstraction/contracts/core/EntryPoint.sol
    function _validateAccountPrepayment(...) internal returns (uint256 validationData) {
        _createSenderIfNeeded(opIndex, opInfo, op.initCode);
        if (paymaster == address(0)) {
            missingAccountFunds = requiredPrefund - balanceOf(sender);  // 若 deposit 不足
        }
        IAccount(sender).validateUserOp{gas: verificationGasLimit}(op, userOpHash, missingAccountFunds);
        if (paymaster == address(0)) {
            if (requiredPrefund > deposit) revert ... "AA21 didn't pay prefund";
            senderInfo.deposit = deposit - requiredPrefund;  // 冻结
        }
    }
```

要点：

1. **先部署**（initCode）再 **validateUserOp**  
2. 无 Paymaster 时：Smart Account 的 `validateUserOp` 可能通过 `_payPrefund` 从合约余额补 BOT  
3. 仍不足 → **AA21**  
4. 从 `deposits[sender]` **扣减 prefund**（冻结，非最终费用）

Smart Account 侧见 [智能账户详解 §6](./智能账户详解.md#6-simpleaccount-源码走读测试链实现)。

---

### 16.7 Paymaster 校验：`_validatePaymasterPrepayment`

```520:553:account-abstraction/contracts/core/EntryPoint.sol
    function _validatePaymasterPrepayment(...) internal returns (bytes memory context, uint256 validationData) {
        if (deposit < requiredPreFund) revert ... "AA31 paymaster deposit too low";
        paymasterInfo.deposit = deposit - requiredPreFund;
        IPaymaster(paymaster).validatePaymasterUserOp{gas: pmVerificationGasLimit}(...);
    }
```

有 Paymaster 时：**不再**从 sender deposit 冻 prefund（sender 的 `missingAccountFunds` 为 0），改从 **Paymaster deposit** 冻结。

---

### 16.8 执行：`_executeUserOp` → `innerHandleOp`

```76:107:account-abstraction/contracts/core/EntryPoint.sol
    function _executeUserOp(...) internal returns (uint256 collected) {
        bytes calldata callData = userOp.callData;
        // 若 callData 以 executeUserOp 开头，走特殊路径；否则：
        innerCall = abi.encodeCall(this.innerHandleOp, (callData, opInfo, context));
        // assembly call 进自身 innerHandleOp
    }
```

`innerHandleOp` 核心：

```340:354:account-abstraction/contracts/core/EntryPoint.sol
        if (callData.length > 0) {
            bool success = Exec.call(mUserOp.sender, 0, callData, callGasLimit);
            if (!success) {
                emit UserOperationRevertReason(...);
                mode = IPaymaster.PostOpMode.opReverted;
            }
        }
        return _postExecution(mode, opInfo, context, actualGas);
```

| 项 | 说明 |
|----|------|
| 调用目标 | **`mUserOp.sender`（Smart Account）** |
| 传入数据 | **`userOp.callData` 原样**（常为 `execute(...)`） |
| gas 上限 | `callGasLimit` |
| 失败 | 发 `UserOperationRevertReason`，不 revert 整笔 `handleOps`（除非 gas 不足等特殊码） |

此时 Smart Account 内 `msg.sender == EntryPoint`。

---

### 16.9 结算：`_postExecution`

执行后按 **实际 gas** 收费，并处理退款与事件：

```685:748:account-abstraction/contracts/core/EntryPoint.sol
    function _postExecution(...) private returns (uint256 actualGasCost) {
        // 有 Paymaster 且 context 非空 → 可调 paymaster.postOp(...)
        // 未用完的 callGasLimit：10% 惩罚（PENALTY_PERCENT = 10）
        actualGasCost = actualGas * gasPrice;
        if (prefund >= actualGasCost) {
            refund = prefund - actualGasCost;
            _incrementDeposit(refundAddress, refund);  // 退给 sender 或 paymaster
            emitUserOperationEvent(opInfo, success, actualGasCost, actualGas);
        }
    }
```

| 机制 | 代码行为 |
|------|----------|
| **gas 单价** | `getUserOpGasPrice`：`min(maxFeePerGas, maxPriorityFeePerGas + basefee)` |
| **多冻少退** | `refund = prefund - actualGasCost` 加回 deposit |
| **少用 gas 惩罚** | 未用完的 execution gas 的 **10%** 仍计入 `actualGas` |
| **事件** | `UserOperationEvent(success, actualGasCost, actualGasUsed)` |

runop 日志里的 `actualGasCost` 即此处算出并从 deposit 实际扣留的金额。

---

### 16.10 `getUserOpHash`

```363:368:account-abstraction/contracts/core/EntryPoint.sol
    function getUserOpHash(PackedUserOperation calldata userOp) public view returns (bytes32) {
        return keccak256(abi.encode(userOp.hash(), address(this), block.chainid));
    }
```

绑定 **EntryPoint 地址 + chainId**，防止跨链 / 跨入口重放。Owner 签名的 `userOpHash` 即此值（再经账户侧 EIP-191 包装）。

---

### 16.11 继承自 StakeManager 的 deposit

```63:66:account-abstraction/contracts/core/StakeManager.sol
    function depositTo(address account) public virtual payable {
        uint256 newDeposit = _incrementDeposit(account, msg.value);
        emit Deposited(account, newDeposit);
    }
```

| 方法 | 说明 |
|------|------|
| `depositTo(addr)` | 任何人可给任意地址充 deposit（runop 常用） |
| `balanceOf(addr)` | 查可用 deposit |
| `receive()` | 直接向 EntryPoint 转 BOT → `depositTo(msg.sender)` |
| `addStake` / `unlockStake` | Paymaster **质押**（Bundler 规则用），与日常 gas deposit 不同 |

---

### 16.12 源码中的关键常量

| 常量 | 值 | 含义 |
|------|-----|------|
| `INNER_GAS_OVERHEAD` | 10000 | `innerHandleOp` 内部预留 |
| `PENALTY_PERCENT` | 10 | 未用完 execution gas 的惩罚比例 |
| `REVERT_REASON_MAX_LEN` | 2048 | revert 原因最大长度 |

---

### 16.13 一条 UserOp 在 EntryPoint 内的调用顺序（小结）

```text
handleOps
  └─ _validatePrepayment
        ├─ getUserOpHash
        ├─ _getRequiredPrefund
        ├─ _validateAccountPrepayment
        │     ├─ _createSenderIfNeeded (initCode → Factory)
        │     ├─ IAccount.validateUserOp  ← SimpleAccount 验签
        │     └─ deposits[sender] -= prefund（无 PM 时）
        ├─ _validateAndUpdateNonce
        └─ _validatePaymasterPrepayment（可选）
  └─ _executeUserOp
        └─ innerHandleOp
              ├─ Exec.call(sender, callData)  ← SimpleAccount.execute
              └─ _postExecution → UserOperationEvent
  └─ _compensate(beneficiary, Σ actualGasCost)
```

EntryPoint **编排**；**不实现** 业务 Swap 逻辑，也 **不替** 用户验 Owner 签（交给 Smart Account 的 `_validateSignature`）。

---

## 17. 相关文档

| 文档 | 内容 |
|------|------|
| [智能账户详解.md](./智能账户详解.md) | Smart Account 两阶段、msg.sender |
| [核心概念.md](./核心概念.md) | UserOp 字段、Gas 付费 |
| [Bundler说明.md](./Bundler说明.md) | 谁调用 handleOps |
| [docs/测试链.md](../docs/测试链.md) | 地址与验证命令 |
| [EntryPoint 源码](../account-abstraction/contracts/core/EntryPoint.sol) | 本仓库 vendored v0.7 |
