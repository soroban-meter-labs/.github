# soroban-meter-labs

Developer tooling for [Stellar](https://stellar.org) smart contracts. We build tools that **complement** the official Stellar tooling, not replace it.

## Our project

### [soroban-meter](https://github.com/soroban-meter-labs/soroban-meter)

Measure what each Soroban contract call costs (CPU, memory, ledger I/O, fees) and fail CI when a change makes it more expensive. It can also search for the largest input a call can take before the network rejects it (experimental).

- **Why:** Soroban has hard resource limits and fees follow resource use, so a small refactor can quietly break a call.
- **What you get:** a `meter` CLI, a Soroban RPC client, report renderers (text and Markdown) and a GitHub Action.
- **Try it:** follow the [testnet tutorial](https://github.com/soroban-meter-labs/soroban-meter/blob/main/docs/tutorial-testnet.md) or the [payout example](https://github.com/soroban-meter-labs/soroban-meter/blob/main/examples/payout/README.md).
- **Status:** early version, [v0.1.0](https://github.com/soroban-meter-labs/soroban-meter/releases/tag/v0.1.0), tested on testnet. See the [roadmap](https://github.com/soroban-meter-labs/soroban-meter/blob/main/ROADMAP.md).
- **Easy to start:** Node 22, no runtime dependencies, tests run offline in seconds.

| Module | What it does |
| --- | --- |
| `core` | Decode simulation results, build and diff reports |
| `rpc` | `simulateTransaction` client with timeouts and retries |
| `report` | Plain-text and Markdown output |
| `cli` | The `meter` command |
| `action` | GitHub Action for CI |

## Contribute

New contributors are welcome.

1. Read the [contributing guide](https://github.com/soroban-meter-labs/soroban-meter/blob/main/CONTRIBUTING.md).
2. Pick an [open issue](https://github.com/soroban-meter-labs/soroban-meter/issues). Issues are labeled by module, effort (`trivial`, `medium`, `high`) and `good first issue`.
3. Comment to claim it, and wait to be assigned.
4. Open one PR per issue with `Closes #N`.

Every issue lists its requirements, the files likely to change, how to test it and a suggested timeframe.

## Talk to us

- Questions and ideas: [Discussions](https://github.com/soroban-meter-labs/soroban-meter/discussions)
- Security issues: see the [security policy](https://github.com/soroban-meter-labs/soroban-meter/blob/main/SECURITY.md) and please do not post them publicly.

Licensed under MIT.
