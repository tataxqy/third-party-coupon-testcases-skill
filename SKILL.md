---
name: third-party-coupon-testcases
description: Generate structured test cases for third-party channel coupon (prepaid voucher) systems. Use when the user needs to create test cases for any third-party channel selling digital prepaid coupons/vouchers, including but not limited to WeChat Pay, Alipay, Douyin, Meituan, or any new channel integration. Covers coupon types (single-item, N-choose-1, N-choose-many, multi-pool), redemption channels (APP MOP/MOD, mini-program, POS), functional testing, reconciliation testing, and exception scenarios. Outputs test cases in Excel format with standard fields - title, directory, owner, preconditions, steps, expected results, priority, type, tags. Supports smoke test, full regression test, and exception-focused test categorization.
---

# Third-Party Channel Coupon Test Case Generator

Generate comprehensive test cases for third-party channel prepaid coupon systems.

## When to Use

Use this skill when:
- A new third-party channel (WeChat, Alipay, Douyin, Meituan, etc.) needs coupon selling capability
- Existing channel expands to new coupon types (single-item -> N-choose-1 -> multi-pool)
- New redemption channel (POS, mini-program) is added
- Regression testing is needed after system changes
- Exception scenario coverage needs to be validated

## Workflow

### Step 1: Gather Requirements

Collect from user or documents:
- Target channel name (WeChat/Alipay/Douyin/etc.)
- Coupon types supported (single-item / N-choose-1 / N-choose-many / multi-pool)
- Redemption channels (APP MOP / APP MOD / WeChat mini-program / Alipay mini-program / POS)
- Payment flow specifics (prepaid, postpaid, mixed)
- Refund rules (auto-refund on expiry, manual, non-refundable)
- Reconciliation requirements (T+0 / T+1, data dimensions)

### Step 2: Load Business Rules

Read `references/business_rules.md` for:
- Coupon type definitions and testing differences
- Channel capability matrix
- Reconciliation data dimensions
- System interaction patterns
- State machine definitions

### Step 3: Load Exception Scenarios

Read `references/exception_scenarios.md` for:
- 32 standardized exception scenarios with EX-xxx codes
- Trigger conditions and expected behaviors
- Priority classifications

### Step 4: Generate Test Cases

Follow `references/testcase_templates.md` for:
- Standard field definitions
- Priority rules (P0/P1/P2)
- Case numbering conventions
- Smoke test minimum set
- Full test case categories

#### Case Generation Order

1. **Smoke tests first** (P0, core flow) — minimum 4 per channel/coupon combo
2. **Normal flow tests** (P0/P1) — cover all coupon types and channels
3. **Exception tests** (P0/P1) — cover all EX-xxx scenarios applicable
4. **Reconciliation tests** (P1) — cover all data dimensions
5. **Portal/operation tests** (P1/P2) — cover configuration and queries

#### Case Numbering

```
[CHANNEL]-[TYPE]-[SCENE]-[SEQ]

Channel: WX/ALI/DY/MT/POS
Type: SINGLE/N1/NM/POOL
Scene: ISSUE/VERIFY/REFUND/RECON/EX
```

### Step 5: Output Format

Generate Excel (.xlsx) with two sheets:

**Sheet 1: Test Cases**
| 标题 | 目录 | 负责人 | 前置条件 | 步骤描述 | 预期结果 | 关联需求 | 优先级 | 类型 | 标签 |

**Sheet 2: Statistics**
- Case count by directory
- Case count by priority
- Case count by channel
- Case count by coupon type

Use `openpyxl` for Excel generation. Follow the xlsx skill for validation.

## Key Testing Principles

1. **Channel differences matter**: Same coupon type behaves differently across channels. Always test per-channel.
2. **State consistency is critical**: Order state, coupon state, and payment state must always be consistent. Test state transitions exhaustively.
3. **Idempotency everywhere**: Duplicate requests (issue, verify, refund, callback) must not cause double processing.
4. **Reconciliation is the safety net**: Every financial discrepancy must be traceable. Test all difference types.
5. **Exception handling > happy path**: Gateway failures, system outages, and timeouts are more likely to cause production issues than normal flow bugs.

## Quick Reference: Coupon Type Test Matrix

| Coupon Type | Must Test |
|-------------|-----------|
| Single-item | Price accuracy, inventory deduction, one-to-one mapping |
| N-choose-1 | SKU selection lock, price differentiation, sub-order linkage |
| N-choose-many | Batch issue, partial refund, quantity limit enforcement |
| Multi-pool | Cross-pool isolation, combination rules, mutual exclusion |

## Quick Reference: Channel Test Matrix

| Channel | Must Test |
|---------|-----------|
| APP MOP/MOD | Login state, offline cache, scan recognition rate |
| Mini-program | Framework limits, auth flow, re-entry behavior |
| POS | Hardware compatibility, offline mode, receipt printing |
| Cross-channel | Same code across channels, state sync, idempotency |
