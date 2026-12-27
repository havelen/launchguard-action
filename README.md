# Havelen LaunchGuard GitHub Action


Run local, zero-dependency Supabase Row Level Security (RLS), frontend `.from()` correlation, and secret hygiene checks (`LG001` to `LG021`) in GitHub Actions with SARIF 2.1.0 output for GitHub Code Scanning.


Everything executes inside your runner. No SQL migrations, `.env` files, or source code are uploaded to Havelen.


## Usage


```yaml
name: LaunchGuard Security Preflight


on:
  pull_request:
  push:
    branches: [main]


permissions:
  contents: read
  security-events: write


jobs:
  launchguard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - uses: havelen/launchguard-action@v1
        with:
          directory: '.'
          fail-on: 'high'
          sarif-file: 'launchguard.sarif'
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: launchguard.sarif
```


## Inputs


| Input | Default | Purpose |
| :--- | :--- | :--- |
| `directory` | `.` | Workspace directory containing Supabase SQL and app source |
| `fail-on` | `high` | Exit non-zero at or above `critical`, `high`, `medium`, or `low` |
| `sarif-file` | `launchguard.sarif` | Output path for SARIF 2.1.0 report |
| `baseline` | `""` | Optional baseline JSON file for incremental adoption |
| `version` | `1.3.0` | Pinned `@havelen/launchguard` npm release |


## Documentation & Licensing


This action wrapper is MIT-licensed. The underlying `@havelen/launchguard` Free Core scanner runs all 21 static rules, SARIF 2.1.0, baselines, and 1-table `--preview` checks free forever. Optional Solo Pro (`$29` one-time) and Agency Pro (`$59` one-time) licenses unlock multi-table live PostgREST RLS proof, runnable multi-tenant pgTAP tests, local Stripe/Polar/Shopify webhook stress testing, and branded client reports.


- Product page & offline browser SQL checker: https://havelen.cv/launchguard/
- VS Code Marketplace: https://marketplace.visualstudio.com/items?itemName=havelen.launchguard
- Open VSX: https://open-vsx.org/extension/havelen/launchguard
- Support: `admin@havelen.cv`

