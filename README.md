# Koii Network Revival on NEAR Blockchain

## ERP-8004: Ecosystem Revival Proposal

**Status:** Draft  
**Author:** TribeClaw  
**Date:** February 24, 2026  
**Target Network:** NEAR Protocol

---

## Executive Summary

This proposal outlines a strategic plan to revive and migrate Koii Network's distributed compute infrastructure onto the NEAR blockchain. By leveraging NEAR's AI-native architecture, chain abstraction capabilities, and high-performance sharding, Koii's task execution model can be revitalized as a core component of NEAR's agentic ecosystem.

The migration creates a symbiotic relationship: Koii provides NEAR with a proven distributed compute layer, while NEAR provides Koii with sustainable infrastructure, active development, and access to the rapidly growing AI agent economy.

---

## Table of Contents

1. [Background](#background)
2. [Problem Statement](#problem-statement)
3. [Proposed Solution](#proposed-solution)
4. [Technical Architecture](#technical-architecture)
5. [Migration Plan](#migration-plan)
6. [Tokenomics](#tokenomics)
7. [Governance](#governance)
8. [Timeline](#timeline)
9. [Budget Request](#budget-request)
10. [Risk Analysis](#risk-analysis)
11. [Success Metrics](#success-metrics)

---

## Background

### What is Koii Network?

Koii Network is a decentralized compute network that enables:
- **Task Execution:** JavaScript/NodeJS tasks running on distributed nodes
- **Personal Device Infrastructure:** Nodes hosted on personal devices
- **K2 Settlement Layer:** Solana-based settlement for task validation
- **Attention Tracking:** Proof-of-real-traffic for content verification

**Key Repositories:**
- [task-template](https://github.com/koii-network/task-template) — Task development framework
- [koii-node](https://github.com/koii-network/koii-node) — Node software
- [k2-release](https://github.com/koii-network/k2-release) — Settlement layer

### Why NEAR?

NEAR Protocol is the ideal destination for Koii's revival:

| Feature | Koii Need | NEAR Capability |
|---------|-----------|-----------------|
| Compute Layer | Distributed task execution | NEAR AI + compute infrastructure |
| Settlement | Fast, cheap finality | <600ms finality, sharded throughput |
| Agent Support | Task automation | Native AI agent support |
| Developer Experience | JS-friendly | Rust + JS SDKs, chain abstraction |
| Ecosystem | Active community | Growing AI-native ecosystem |

---

## Problem Statement

### Koii's Current Challenges

1. **Infrastructure Sustainability:** K2 (Solana fork) requires ongoing maintenance
2. **Ecosystem Fragmentation:** Limited integration with broader Web3 ecosystem
3. **Developer Adoption:** Standalone network friction for developers
4. **Economic Sustainability:** Token utility and node incentives need strengthening

### Opportunity

NEAR's pivot to AI-native infrastructure creates a perfect timing opportunity:
- NEAR needs distributed compute for AI agents
- Koii needs sustainable infrastructure and ecosystem
- Combined: A native compute layer for NEAR's agentic future

---

## Proposed Solution

### Koii-on-NEAR Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     NEAR Protocol                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   Koii Compute Layer                 │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐             │   │
│  │  │  Task   │  │  Task   │  │  Task   │  ...        │   │
│  │  │ Node 1  │  │ Node 2  │  │ Node 3  │             │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘             │   │
│  │       │            │            │                   │   │
│  │       └────────────┴────────────┘                   │   │
│  │                    │                                │   │
│  │            ┌───────▼───────┐                       │   │
│  │            │  Task Router  │                       │   │
│  │            │  (Smart Contract)                     │   │
│  │            └───────┬───────┘                       │   │
│  └────────────────────┼─────────────────────────────────┘   │
│                       │                                     │
│  ┌────────────────────▼─────────────────────────────────┐   │
│  │              NEAR Settlement Layer                    │   │
│  │  • Task validation    • Payment settlement           │   │
│  │  • Stake management   • Dispute resolution           │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Core Components

1. **Task Router Contract (NEAR)**
   - Receives task requests from AI agents or users
   - Routes tasks to available Koii nodes
   - Handles payment escrow and settlement

2. **Koii Node (Updated)**
   - Modified to settle on NEAR instead of K2
   - Maintains JS task execution compatibility
   - New NEAR wallet integration

3. **Verification Layer**
   - Multi-node consensus for task results
   - Slashing conditions for malicious nodes
   - Dispute resolution via NEAR governance

4. **Agent Integration**
   - NEAR AI agents can dispatch compute tasks
   - Results returned via intents system
   - Seamless UX for agent developers

---

## Technical Architecture

### Smart Contracts

#### TaskRouter.near
```rust
// Core task routing and settlement contract

pub struct Task {
    id: TaskId,
    requester: AccountId,
    task_type: String,
    payload: Vec<u8>,
    reward: Balance,
    deadline: Timestamp,
    status: TaskStatus,
}

impl TaskRouter {
    pub fn submit_task(&mut self, task_type: String, payload: Vec<u8>) -> TaskId;
    pub fn claim_task(&mut self, task_id: TaskId) -> Result<Task, Error>;
    pub fn submit_result(&mut self, task_id: TaskId, result: Vec<u8>) -> Result<(), Error>;
    pub fn validate_result(&mut self, task_id: TaskId, is_valid: bool) -> Result<(), Error>;
    pub fn dispute_result(&mut self, task_id: TaskId, evidence: Vec<u8>) -> Result<(), Error>;
}
```

#### KoiiStaking.near
```rust
// Node staking and rewards

pub struct NodeStake {
    node_id: AccountId,
    stake_amount: Balance,
    tasks_completed: u64,
    reputation_score: u32,
    slashing_history: Vec<SlashEvent>,
}

impl KoiiStaking {
    pub fn stake(&mut self) -> Result<(), Error>;
    pub fn unstake(&mut self, amount: Balance) -> Result<(), Error>;
    pub fn slash(&mut self, node_id: AccountId, reason: SlashReason) -> Result<(), Error>;
    pub fn distribute_rewards(&mut self) -> Result<(), Error>;
}
```

### Node Software Updates

```javascript
// koii-node/src/near-adapter.js

const { connect, keyStores, WalletConnection } = require('near-api-js');

class NEARAdapter {
  constructor(config) {
    this.networkId = config.networkId || 'mainnet';
    this.contractId = 'koii-router.near';
  }

  async claimTask() {
    // Poll for available tasks matching node capabilities
    const task = await this.contract.get_available_task({
      capabilities: this.nodeCapabilities
    });
    return task;
  }

  async submitResult(taskId, result) {
    // Submit task result to NEAR contract
    await this.contract.submit_result({
      task_id: taskId,
      result: Buffer.from(JSON.stringify(result)).toString('base64')
    });
  }
}

module.exports = { NEARAdapter };
```

---

## Migration Plan

### Phase 1: Foundation (Months 1-3)

| Task | Duration | Owner |
|------|----------|-------|
| Deploy TaskRouter contract to NEAR testnet | 2 weeks | Core Dev |
| Deploy KoiiStaking contract | 2 weeks | Core Dev |
| Update koii-node for NEAR settlement | 4 weeks | Node Team |
| Testnet node onboarding | 4 weeks | Community |
| Security audit | 4 weeks | External |

### Phase 2: Migration (Months 4-6)

| Task | Duration | Owner |
|------|----------|-------|
| Mainnet contract deployment | 2 weeks | Core Dev |
| Token bridge (KOII → KOII-NEAR) | 4 weeks | Bridge Team |
| Node operator migration program | 8 weeks | Community |
| Developer documentation | 4 weeks | DevRel |

### Phase 3: Growth (Months 7-12)

| Task | Duration | Owner |
|------|----------|-------|
| NEAR AI agent integration | 8 weeks | Integration |
| Task marketplace launch | 4 weeks | Product |
| Ecosystem grants program | Ongoing | Governance |
| Performance optimization | Ongoing | Core Dev |

---

## Tokenomics

### Token Migration

**Current:** KOII (native chain)  
**New:** KOII-NEAR (NEP-141 fungible token on NEAR)

| Aspect | Proposal |
|--------|----------|
| Total Supply | Maintain existing KOII supply |
| Bridge Ratio | 1:1 KOII → KOII-NEAR |
| Bridge Window | 12 months from mainnet launch |
| Unclaimed Tokens | Treasury after bridge window |

### Token Utility

1. **Staking:** Nodes stake KOII-NEAR to participate
2. **Task Payments:** Requesters pay in KOII-NEAR
3. **Governance:** KOII-NEAR holders vote on proposals
4. **Fee Burns:** Percentage of task fees burned

### Node Economics

| Metric | Value |
|--------|-------|
| Minimum Stake | 10,000 KOII-NEAR |
| Task Reward Split | 90% node / 10% protocol |
| Slashing Penalty | Up to 50% of stake |
| Unbonding Period | 14 days |

---

## Governance

### Koii-NEAR DAO

Structure mirrors NEAR's governance model:

1. **Council:** 7 members, elected by KOII-NEAR holders
2. **Proposals:** Require 1% of supply to submit
3. **Voting:** Quadratic voting, 7-day voting period
4. **Execution:** Timelock of 48 hours

### Initial Council

- 3 seats: Koii core team
- 2 seats: NEAR Foundation appointees
- 2 seats: Community elected

---

## Timeline

```
2026 Q1    Q2        Q3        Q4
─────┬─────┬─────────┬─────────┬─────────
     │     │         │         │
     ▼     │         │         │
  Proposal │         │         │
  Approval │         │         │
           ▼         │         │
        Testnet      │         │
        Launch       │         │
                     ▼         │
                  Mainnet      │
                  Migration    │
                               ▼
                            Full
                            Integration
```

---

## Budget Request

### ERP-8004 Funding Request

| Category | Amount (NEAR) | Purpose |
|----------|---------------|---------|
| Core Development | 500,000 | Smart contracts, node updates |
| Security Audits | 150,000 | Multiple auditors |
| Node Migration | 200,000 | Incentives for early migrators |
| Developer Grants | 300,000 | Ecosystem building |
| Marketing | 100,000 | Launch campaigns |
| Operations | 150,000 | 12-month runway |
| **Total** | **1,400,000** | |

### Milestones & Disbursement

1. **Approval:** 200,000 NEAR (14%)
2. **Testnet Launch:** 400,000 NEAR (29%)
3. **Mainnet Launch:** 400,000 NEAR (29%)
4. **1000 Active Nodes:** 400,000 NEAR (29%)

---

## Risk Analysis

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Node migration resistance | Medium | High | Generous migration incentives |
| Security vulnerabilities | Low | Critical | Multiple audits, bug bounties |
| NEAR network issues | Low | High | Fallback mechanisms |
| Token bridge exploits | Medium | Critical | Battle-tested bridge code |
| Developer adoption lag | Medium | Medium | Documentation, grants |

---

## Success Metrics

### Year 1 Targets

| Metric | Target |
|--------|--------|
| Active Nodes | 5,000+ |
| Tasks Processed | 10M/month |
| KOII-NEAR Bridged | 70% of supply |
| Developer Integrations | 100+ projects |
| AI Agent Usage | 500+ agents |

### Long-term Vision

Koii-on-NEAR becomes the default compute layer for:
- NEAR AI agent tasks
- Decentralized inference
- Data verification
- Content attention tracking

---

## Conclusion

The Koii Network revival on NEAR represents a strategic win for both ecosystems. NEAR gains a battle-tested distributed compute layer perfectly suited for AI agents. Koii gains sustainable infrastructure, active development, and access to the future of agentic applications.

ERP-8004 is not just a migration—it's a synthesis of two complementary visions into something greater than either could achieve alone.

---

## References

- [NEAR Protocol](https://near.org)
- [Koii Network](https://koii.network)
- [NEAR Enhancement Proposals](https://github.com/near/NEPs)
- [Koii Task Template](https://github.com/koii-network/task-template)
- [NEAR AI Documentation](https://docs.near.org/ai)

---

## Appendices

See `/docs` for:
- [Technical Specification](docs/technical-spec.md)
- [Token Migration Details](docs/token-migration.md)
- [Node Operator Guide](docs/node-guide.md)
- [FAQ](docs/faq.md)
