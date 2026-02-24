# Technical Specification

## Koii-on-NEAR Technical Architecture

### 1. Smart Contract Interfaces

#### TaskRouter Contract

```rust
use near_sdk::borsh::{self, BorshDeserialize, BorshSerialize};
use near_sdk::collections::{LookupMap, UnorderedMap};
use near_sdk::{env, near_bindgen, AccountId, Balance, Promise, Timestamp};

#[near_bindgen]
#[derive(BorshDeserialize, BorshSerialize)]
pub struct TaskRouter {
    tasks: UnorderedMap<TaskId, Task>,
    node_assignments: LookupMap<TaskId, AccountId>,
    pending_results: LookupMap<TaskId, Vec<TaskResult>>,
    task_counter: u64,
}

#[derive(BorshDeserialize, BorshSerialize)]
pub struct Task {
    pub id: TaskId,
    pub requester: AccountId,
    pub task_type: String,
    pub payload_hash: CryptoHash,
    pub reward: Balance,
    pub created_at: Timestamp,
    pub deadline: Timestamp,
    pub status: TaskStatus,
    pub required_stake: Balance,
    pub verification_threshold: u8, // Number of nodes that must agree
}

#[derive(BorshDeserialize, BorshSerialize)]
pub enum TaskStatus {
    Open,
    Claimed,
    Submitted,
    Verifying,
    Completed,
    Disputed,
    Cancelled,
}

#[near_bindgen]
impl TaskRouter {
    #[init]
    pub fn new() -> Self {
        Self {
            tasks: UnorderedMap::new(b"t"),
            node_assignments: LookupMap::new(b"n"),
            pending_results: LookupMap::new(b"r"),
            task_counter: 0,
        }
    }

    #[payable]
    pub fn submit_task(
        &mut self,
        task_type: String,
        payload_hash: CryptoHash,
        deadline_hours: u64,
        verification_threshold: u8,
    ) -> TaskId {
        let task_id = self.task_counter;
        self.task_counter += 1;

        let task = Task {
            id: task_id,
            requester: env::predecessor_account_id(),
            task_type,
            payload_hash,
            reward: env::attached_deposit(),
            created_at: env::block_timestamp(),
            deadline: env::block_timestamp() + (deadline_hours * 3600 * 1_000_000_000),
            status: TaskStatus::Open,
            required_stake: env::attached_deposit() / 10, // 10% stake requirement
            verification_threshold,
        };

        self.tasks.insert(&task_id, &task);
        task_id
    }

    pub fn claim_task(&mut self, task_id: TaskId) -> Result<Task, String> {
        let mut task = self.tasks.get(&task_id).ok_or("Task not found")?;
        
        if task.status != TaskStatus::Open {
            return Err("Task not available".to_string());
        }

        // Verify node has sufficient stake via cross-contract call
        // (simplified for spec)

        task.status = TaskStatus::Claimed;
        self.tasks.insert(&task_id, &task);
        self.node_assignments.insert(&task_id, &env::predecessor_account_id());

        Ok(task)
    }

    pub fn submit_result(&mut self, task_id: TaskId, result_hash: CryptoHash) -> Result<(), String> {
        let node = env::predecessor_account_id();
        let assigned = self.node_assignments.get(&task_id).ok_or("Not assigned")?;
        
        if node != assigned {
            return Err("Not assigned to this task".to_string());
        }

        let mut task = self.tasks.get(&task_id).ok_or("Task not found")?;
        task.status = TaskStatus::Submitted;
        self.tasks.insert(&task_id, &task);

        // Store result for verification
        let result = TaskResult {
            node,
            result_hash,
            submitted_at: env::block_timestamp(),
        };

        let mut results = self.pending_results.get(&task_id).unwrap_or_default();
        results.push(result);
        self.pending_results.insert(&task_id, &results);

        Ok(())
    }
}
```

### 2. Node Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Koii Node v2.0                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │   Task Engine   │  │  NEAR Adapter   │                  │
│  │   (NodeJS 20)   │  │                 │                  │
│  │                 │  │  • Wallet mgmt  │                  │
│  │  • Task fetch   │  │  • TX signing   │                  │
│  │  • Execution    │  │  • State sync   │                  │
│  │  • Result gen   │  │  • RPC calls    │                  │
│  └────────┬────────┘  └────────┬────────┘                  │
│           │                    │                            │
│           └────────┬───────────┘                            │
│                    │                                        │
│           ┌────────▼────────┐                              │
│           │  Local Storage  │                              │
│           │  (LevelDB)      │                              │
│           └────────┬────────┘                              │
│                    │                                        │
│           ┌────────▼────────┐                              │
│           │   REST API      │                              │
│           │   (Port 8080)   │                              │
│           └─────────────────┘                              │
└─────────────────────────────────────────────────────────────┘
```

### 3. Task Execution Flow

```
                    Task Requester
                          │
                          ▼
              ┌───────────────────────┐
              │ 1. Submit Task + NEAR │
              │    (TaskRouter)       │
              └───────────┬───────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │ 2. Task Available     │
              │    (Event emitted)    │
              └───────────┬───────────┘
                          │
            ┌─────────────┼─────────────┐
            ▼             ▼             ▼
      ┌──────────┐  ┌──────────┐  ┌──────────┐
      │  Node A  │  │  Node B  │  │  Node C  │
      │  claims  │  │  claims  │  │  claims  │
      └────┬─────┘  └────┬─────┘  └────┬─────┘
           │             │             │
           ▼             ▼             ▼
      ┌──────────┐  ┌──────────┐  ┌──────────┐
      │ Execute  │  │ Execute  │  │ Execute  │
      │  Task    │  │  Task    │  │  Task    │
      └────┬─────┘  └────┬─────┘  └────┬─────┘
           │             │             │
           └─────────────┼─────────────┘
                         ▼
              ┌───────────────────────┐
              │ 3. Submit Results     │
              │    (Hash consensus)   │
              └───────────┬───────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │ 4. Verify & Settle    │
              │    (TaskRouter)       │
              └───────────┬───────────┘
                          │
            ┌─────────────┼─────────────┐
            ▼             ▼             ▼
      ┌──────────┐  ┌──────────┐  ┌──────────┐
      │ Reward   │  │ Reward   │  │ Reward   │
      │ Node A   │  │ Node B   │  │ Node C   │
      └──────────┘  └──────────┘  └──────────┘
```

### 4. Consensus Mechanism

**Verification Threshold:** Tasks specify how many nodes must agree on a result.

```
If verification_threshold = 3:
  - 3 nodes execute independently
  - Each submits result_hash
  - If ≥2 hashes match → consensus reached
  - Matching nodes rewarded
  - Divergent nodes penalized
```

**Dispute Resolution:**
1. Any staker can challenge a result within 24 hours
2. Challenge requires deposit (returned if successful)
3. Additional nodes re-execute task
4. Majority result wins
5. Losers slashed, winners receive slash + bounty

### 5. NEAR Integration Points

| Integration | Method | Purpose |
|-------------|--------|---------|
| Task Submission | Direct contract call | Create tasks |
| Node Registration | Staking contract | Register nodes |
| Result Verification | Cross-contract call | Validate results |
| Payment Settlement | Promise chains | Distribute rewards |
| Governance | DAO contract | Protocol upgrades |

### 6. Security Considerations

1. **Stake-Based Sybil Resistance:** Minimum stake prevents spam nodes
2. **Slashing:** Malicious behavior penalized
3. **Timeouts:** Tasks expire if not completed
4. **Encryption:** Payload encryption for sensitive tasks
5. **Rate Limiting:** Per-account task submission limits
