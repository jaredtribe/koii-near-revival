# Frequently Asked Questions

## General

### What is ERP-8004?

ERP-8004 (Ecosystem Revival Proposal 8004) is a formal proposal to migrate Koii Network's infrastructure to NEAR Protocol. It includes technical specifications, tokenomics, governance structure, and funding requirements.

### Why move from K2 to NEAR?

1. **Sustainability:** NEAR provides robust, actively developed infrastructure
2. **Ecosystem:** Access to NEAR's growing AI agent ecosystem
3. **Performance:** Sub-second finality, high throughput
4. **Developer Experience:** Better tooling and documentation
5. **Future-Proofing:** NEAR's AI-native focus aligns with Koii's mission

### What happens to the original Koii chain (K2)?

K2 will continue operating during the migration period. After the 12-month migration window:
- K2 will be maintained in read-only mode
- Token bridge remains operational
- New development focuses on NEAR

## Tokens

### Will my KOII tokens be valid?

Yes. All KOII tokens can be migrated 1:1 to KOII-NEAR tokens on NEAR Protocol.

### Is there a deadline to migrate?

The primary migration window is 12 months. After that, migration remains possible but without bonus incentives.

### What about staked KOII?

Staked KOII must be unstaked before migration. The unbonding period applies. Plan accordingly.

### Will KOII-NEAR be listed on exchanges?

This depends on exchange decisions. The team will work with exchanges to support KOII-NEAR listings.

## Node Operators

### Do I need to run a new node?

Yes. The node software will be updated to settle on NEAR instead of K2. Existing operators can upgrade in place.

### Will my reputation carry over?

Yes. Node reputation scores will be migrated to the NEAR-based system.

### What are the new staking requirements?

- Minimum stake: 10,000 KOII-NEAR
- Unbonding period: 14 days
- Slashing: Up to 50% for malicious behavior

### Can I run a node without staking?

No. Staking is required to prevent Sybil attacks and ensure node accountability.

## Technical

### Is the task format changing?

Tasks remain JavaScript/NodeJS based. The main change is settlement—results are verified and paid on NEAR instead of K2.

### What NEAR features does Koii use?

- NEP-141 tokens (KOII-NEAR)
- Smart contracts (TaskRouter, Staking)
- Cross-contract calls
- NEAR AI integration (for agent tasks)

### How fast is task settlement?

NEAR provides ~1 second finality. Task settlement typically completes within 2-3 blocks.

### Is there a testnet?

Yes. Koii-NEAR testnet will launch on NEAR testnet before mainnet migration.

## Governance

### How are decisions made?

Through the Koii-NEAR DAO:
- Proposals require 1% of supply to submit
- 7-day voting period
- Quadratic voting
- 48-hour timelock for execution

### Who controls the DAO initially?

Initial council composition:
- 3 seats: Koii core team
- 2 seats: NEAR Foundation appointees  
- 2 seats: Community elected

### Can the migration be reversed?

Technically possible via governance vote, but not anticipated. The migration is designed to be permanent.

## Security

### Has the code been audited?

Audits are planned before mainnet launch:
- Smart contract audit (2 firms)
- Bridge audit
- Node software review

### What if the bridge is exploited?

- Bridge uses multi-sig control
- Emergency pause functionality
- Insurance fund for covered events
- Bug bounty program active

### How is my stake protected?

- Slashing only for provable misbehavior
- Unbonding period prevents instant drainage
- Governance oversight of slashing events

## Timeline

### When does migration start?

Pending ERP-8004 approval:
- Q2 2026: Testnet launch
- Q3 2026: Mainnet migration begins
- Q4 2026: Full integration

### How long does migration take?

Individual token migration: ~15 minutes
Full ecosystem migration: 6-12 months

## Support

### Where can I get help?

- Discord: discord.koii.network
- Telegram: t.me/koiinetwork
- Documentation: docs.koii.near
- GitHub Issues: github.com/koii-network

### How do I report bugs?

- Security issues: security@koii.network
- General bugs: GitHub Issues
- Feature requests: Governance forum
