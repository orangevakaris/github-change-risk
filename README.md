# GitHub Change Risk

A GitHub Action that returns deterministic risk signals for a public compare range. It is designed as a quick review aid, not a security audit.

```yaml
- uses: orangevakaris/github-change-risk@v1
  id: change-risk
  with:
    repository: ${{ github.repository }}
    base: ${{ github.event.pull_request.base.sha }}
    head: ${{ github.event.pull_request.head.sha }}
```

The Action writes `risk-score`, `risk-level`, and a compact JSON `report` to its outputs and includes a readable workflow summary.

## Per-file report

The default report is free. To request the per-file report, send at least `0.01` native USDC on Base to `0x5157E1783c81DA37DAa8Bb490c68b30aB0e9D3A7`, wait for confirmation, then provide its transaction hash:

```yaml
- uses: orangevakaris/github-change-risk@v1
  with:
    repository: owner/repository
    base: main
    head: feature-branch
    payment-tx: ${{ secrets.BASE_USDC_PAYMENT_TX }}
```

This Action only supports public repositories. The API service is at <https://76.13.79.47.nip.io> and its OpenAPI contract is available at <https://76.13.79.47.nip.io/openapi.json>.

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `repository` | Yes | Public repository in `owner/repository` form. |
| `base` | Yes | Base commit SHA or ref. |
| `head` | Yes | Head commit SHA or ref. |
| `payment-tx` | No | Confirmed Base USDC payment transaction for a per-file report. |
| `api-url` | No | API base URL, useful for testing. |

## License

MIT. See [LICENSE](LICENSE).
