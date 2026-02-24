# Node Operator Guide

## Running a Koii Node on NEAR

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | 2 cores | 4+ cores |
| RAM | 4 GB | 8+ GB |
| Storage | 50 GB SSD | 100+ GB SSD |
| Network | 10 Mbps | 50+ Mbps |
| OS | Ubuntu 20.04+ | Ubuntu 22.04 |

### Installation

#### Option 1: Docker (Recommended)

```bash
# Pull the latest image
docker pull koii/node-near:latest

# Create data directory
mkdir -p ~/.koii-near

# Run the node
docker run -d \
  --name koii-node \
  -v ~/.koii-near:/data \
  -p 8080:8080 \
  -e NEAR_NETWORK=mainnet \
  -e NEAR_ACCOUNT_ID=your-node.near \
  koii/node-near:latest
```

#### Option 2: From Source

```bash
# Clone the repository
git clone https://github.com/koii-network/koii-node-near
cd koii-node-near

# Install dependencies
npm install

# Configure
cp .env.example .env
# Edit .env with your NEAR credentials

# Start
npm run start
```

### Configuration

#### Environment Variables

```bash
# .env file

# NEAR Configuration
NEAR_NETWORK=mainnet
NEAR_ACCOUNT_ID=your-node.near
NEAR_PRIVATE_KEY=ed25519:...

# Node Configuration
NODE_PORT=8080
DATA_DIR=/data
LOG_LEVEL=info

# Task Configuration
MAX_CONCURRENT_TASKS=5
TASK_TYPES=compute,inference,verification

# Staking
AUTO_STAKE=true
MIN_STAKE_BALANCE=10000
```

#### Task Types

| Type | Description | Requirements |
|------|-------------|--------------|
| `compute` | General JavaScript execution | Standard |
| `inference` | ML model inference | GPU optional |
| `verification` | Data/content verification | Standard |
| `scraping` | Web data extraction | Proxy recommended |

### Staking

Before your node can accept tasks, you must stake KOII-NEAR:

```bash
# Using koii-cli
koii-cli stake 10000 --account your-node.near

# Or via web interface at stake.koii.near
```

**Minimum Stake:** 10,000 KOII-NEAR
**Unbonding Period:** 14 days
**Slashing Risk:** Up to 50% for malicious behavior

### Monitoring

#### Health Check Endpoint

```bash
curl http://localhost:8080/health
# Returns: {"status": "healthy", "tasks_completed": 1234, "uptime": "72h"}
```

#### Metrics

Prometheus metrics available at `/metrics`:

```
koii_tasks_completed_total
koii_tasks_failed_total
koii_current_stake
koii_rewards_earned
koii_node_uptime_seconds
```

#### Dashboard

Access the node dashboard at `http://localhost:8080/dashboard`

### Rewards

| Factor | Impact |
|--------|--------|
| Uptime | Higher uptime = more task assignments |
| Speed | Faster completion = priority for new tasks |
| Accuracy | Correct results = reputation boost |
| Stake | Higher stake = more task slots |

**Reward Distribution:**
- 90% to node operator
- 10% to protocol treasury

### Troubleshooting

#### Node Not Receiving Tasks

1. Check stake balance: `koii-cli balance your-node.near`
2. Verify registration: `koii-cli node status`
3. Check network connectivity to NEAR RPC
4. Review logs: `docker logs koii-node`

#### Task Execution Failures

1. Check resource usage (CPU/RAM)
2. Verify task type is enabled in config
3. Check for timeout issues
4. Review task-specific logs

#### Slashing Events

If slashed:
1. Check slashing reason in explorer
2. Review task results that triggered slash
3. Fix underlying issue
4. Re-stake after unbonding period

### Best Practices

1. **Redundancy:** Run multiple nodes for reliability
2. **Monitoring:** Set up alerts for downtime
3. **Updates:** Keep node software current
4. **Security:** Use hardware wallet for staking
5. **Backup:** Regular backup of node data directory
