# RustChain Mining Status Badge Action

This GitHub Action allows RustChain miners to automatically display their real-time mining status (Active/Idle/Inactive) and antiquity multiplier on their GitHub profiles or repository READMEs.

## Usage

Add the following to your workflow:

```yaml
steps:
  - uses: actions/checkout@v4
  - name: Update Mining Badge
    uses: AdnanMehr8/rustchain-mining-badge-action@v1
    with:
      miner_id: 'your-miner-id'
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `miner_id` | Your RustChain Miner ID | Yes | N/A |
| `style` | Shields.io style | No | `flat-square` |

## License
MIT
