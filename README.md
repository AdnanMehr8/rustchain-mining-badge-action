# RustChain Mining Status Action

This GitHub Action monitors the mining status of a RustChain miner and provides a dynamic [shields.io](https://shields.io) badge URL.

## Usage

### Simple Status Check

```yaml
steps:
  - name: Check RustChain Status
    uses: AdnanMehr8/rustchain-mining-badge-action@v1
    with:
      miner_id: 'YOUR_MINER_ID'
```

### Display Badge in README

Add this to your repository's README:

```markdown
![Mining Status](https://img.shields.io/endpoint?url=https://rustchain.org/api/badge/YOUR_MINER_ID)
```

## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `miner_id` | Your RustChain Miner ID (wallet address) | **Yes** | - |
| `node_url` | The RustChain node URL | No | `https://rustchain.org` |

## Outputs

| Name | Description |
|------|-------------|
| `status` | Mining status (`Active`, `Idle`, `Inactive`) |
| `multiplier` | Antiquity multiplier for vintage hardware |
| `badge_url` | The full shields.io endpoint URL |

## License

MIT
