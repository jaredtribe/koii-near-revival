# Token Migration Guide

## KOII → KOII-NEAR Migration

### Overview

The token migration enables KOII holders to move their tokens from the native Koii chain (K2) to NEAR Protocol as KOII-NEAR (NEP-141 standard).

### Migration Details

| Parameter | Value |
|-----------|-------|
| Bridge Ratio | 1:1 |
| Migration Window | 12 months from mainnet launch |
| Minimum Migration | 100 KOII |
| Bridge Fee | 0.1% (burned) |
| Cooldown Period | None |

### Migration Process

#### Step 1: Connect Wallets

1. Visit [bridge.koii.near](https://bridge.koii.near) (placeholder)
2. Connect your Koii wallet (Finnie or compatible)
3. Connect your NEAR wallet (NEAR Wallet, MyNEARWallet, etc.)

#### Step 2: Initiate Migration

```
Source Chain: Koii (K2)
Target Chain: NEAR Protocol
Token: KOII → KOII-NEAR
```

1. Enter amount to migrate
2. Review fees and recipient address
3. Sign transaction on Koii side
4. Wait for bridge confirmation (typically 10-15 minutes)

#### Step 3: Receive KOII-NEAR

Once confirmed:
- KOII-NEAR tokens appear in your NEAR wallet
- Original KOII tokens are locked in bridge contract
- Transaction hash provided for verification

### Smart Contract Addresses

| Contract | Address | Purpose |
|----------|---------|---------|
| Bridge (Koii side) | `koii_bridge_v1` | Lock KOII tokens |
| Bridge (NEAR side) | `koii-bridge.near` | Mint KOII-NEAR |
| Token Contract | `koii-token.near` | NEP-141 token |

### Token Contract (NEP-141)

```rust
// koii-token.near
#[near_bindgen]
impl KoiiToken {
    pub fn ft_metadata(&self) -> FungibleTokenMetadata {
        FungibleTokenMetadata {
            spec: "ft-1.0.0".to_string(),
            name: "Koii Token".to_string(),
            symbol: "KOII".to_string(),
            icon: Some(KOII_ICON.to_string()),
            reference: None,
            reference_hash: None,
            decimals: 9, // Matching original KOII decimals
        }
    }
}
```

### Post-Migration Token Utility

KOII-NEAR can be used for:

1. **Node Staking:** Stake to operate a Koii node
2. **Task Payments:** Pay for task execution
3. **Governance:** Vote on protocol proposals
4. **LP Provision:** Provide liquidity on NEAR DEXs

### Migration Incentives

Early migrators receive bonus rewards:

| Migration Window | Bonus |
|------------------|-------|
| Month 1 | +10% KOII-NEAR |
| Month 2-3 | +5% KOII-NEAR |
| Month 4-6 | +2% KOII-NEAR |
| Month 7-12 | No bonus |

### FAQ

**Q: What happens to unmigrated KOII after 12 months?**
A: Unmigrated KOII remains on K2. The bridge remains operational but with reduced support.

**Q: Can I migrate back to K2?**
A: Initially no. Two-way bridge may be enabled based on governance vote.

**Q: Are there tax implications?**
A: Consult your tax advisor. Migration may be treated as a taxable event in some jurisdictions.

**Q: What if the bridge has issues?**
A: Multi-sig controlled by Koii-NEAR DAO can pause/recover bridge operations.
