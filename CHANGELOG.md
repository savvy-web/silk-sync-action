# @savvy-web/pnpm-module-template

## 1.4.67

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.47.0 | ^0.47.1 |
| @effected/github | dependency | updated | ^0.47.0 | ^0.47.1 |
| @effected/github-actions | dependency | updated | ^0.47.0 | ^0.47.1 |
| @effected/glob | dependency | updated | ^0.28.0 | ^0.28.1 |
| @effected/jsonc | dependency | updated | ^0.28.0 | ^0.28.1 |
| @effected/toml | dependency | updated | ^0.26.0 | ^0.26.1 |
| @effected/walker | dependency | updated | ^0.41.0 | ^0.41.1 |
| @effected/yaml | dependency | updated | ^0.36.0 | ^0.36.1 |

[#556][#556]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#556]: https://github.com/savvy-web/silk-sync-action/pull/556

## 1.4.66

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.2.1 | 4.2.2 |
| @effected/config-file | dependency | updated | ^0.43.2 | ^0.47.0 |
| @effected/github | dependency | updated | ^0.42.0 | ^0.47.0 |
| @effected/github-actions | dependency | updated | ^0.46.7 | ^0.47.0 |
| @effected/glob | dependency | updated | ^0.27.1 | ^0.28.0 |
| @effected/jsonc | dependency | updated | ^0.27.0 | ^0.28.0 |
| @effected/toml | dependency | updated | ^0.24.0 | ^0.26.0 |
| @effected/walker | dependency | updated | ^0.38.1 | ^0.41.0 |
| @effected/yaml | dependency | updated | ^0.34.2 | ^0.36.0 |
| effect | dependency | updated | 4.2.1 | 4.2.2 |

[#553][#553]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#553]: https://github.com/savvy-web/silk-sync-action/pull/553

## 1.4.65

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.43.1 | ^0.43.2 |
| @effected/github | dependency | updated | ^0.41.0 | ^0.42.0 |
| @effected/github-actions | dependency | updated | ^0.46.6 | ^0.46.7 |

[#547][#547]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#547]: https://github.com/savvy-web/silk-sync-action/pull/547

## 1.4.64

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.43.0 | ^0.43.1 |
| @effected/github | dependency | updated | ^0.40.1 | ^0.41.0 |
| @effected/github-actions | dependency | updated | ^0.46.3 | ^0.46.6 |
| @effected/glob | dependency | updated | ^0.27.0 | ^0.27.1 |
| @effected/walker | dependency | updated | ^0.38.0 | ^0.38.1 |

[#542][#542]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#542]: https://github.com/savvy-web/silk-sync-action/pull/542

## 1.4.63

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.41.0 | ^0.43.0 |
| @effected/github | dependency | updated | ^0.38.0 | ^0.40.1 |
| @effected/github-actions | dependency | updated | ^0.43.0 | ^0.46.3 |
| @effected/glob | dependency | updated | ^0.26.0 | ^0.27.0 |
| @effected/walker | dependency | updated | ^0.37.0 | ^0.38.0 |
| @effected/yaml | dependency | updated | ^0.34.0 | ^0.34.2 |

[#539][#539]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#539]: https://github.com/savvy-web/silk-sync-action/pull/539

## 1.4.62

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.42.0 | ^0.43.0 |

[#536][#536]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#536]: https://github.com/savvy-web/silk-sync-action/pull/536

## 1.4.61

### Refactoring

- The `pre` and `main` steps now read only `GITHUB_REPOSITORY_OWNER` from the runner context instead of decoding the whole `github` context, using `ActionEnvironment.pickGitHub` from `@effected/github-actions` 0.42. On a GitHub-hosted or self-hosted runner nothing changes, because every context variable is set. [#530][#530]

### Thanks

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#530]: https://github.com/savvy-web/silk-sync-action/pull/530

## 1.4.60

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.40.0 | ^0.41.0 |
| @effected/github-actions | dependency | updated | ^0.40.3 | ^0.42.0 |
| @effected/glob | dependency | updated | ^0.25.0 | ^0.26.0 |
| @effected/walker | dependency | updated | ^0.36.0 | ^0.37.0 |

[#528][#528]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#528]: https://github.com/savvy-web/silk-sync-action/pull/528

## 1.4.59

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.2.0 | 4.2.1 |
| @effected/config-file | dependency | updated | ^0.39.0 | ^0.40.0 |
| @effected/github-actions | dependency | updated | ^0.40.2 | ^0.40.3 |
| effect | dependency | updated | 4.2.0 | 4.2.1 |

[#525][#525]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#525]: https://github.com/savvy-web/silk-sync-action/pull/525

## 1.4.58

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.38.0 | ^0.39.0 |
| @effected/github-actions | dependency | updated | ^0.40.1 | ^0.40.2 |
| @effected/yaml | dependency | updated | ^0.33.0 | ^0.34.0 |

[#519][#519]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#519]: https://github.com/savvy-web/silk-sync-action/pull/519

## 1.4.57

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.36.0 | ^0.38.0 |
| @effected/github | dependency | updated | ^0.36.0 | ^0.38.0 |
| @effected/github-actions | dependency | updated | ^0.39.0 | ^0.40.1 |
| @effected/glob | dependency | updated | ^0.24.0 | ^0.25.0 |
| @effected/jsonc | dependency | updated | ^0.26.0 | ^0.27.0 |
| @effected/toml | dependency | updated | ^0.23.0 | ^0.24.0 |
| @effected/walker | dependency | updated | ^0.34.0 | ^0.36.0 |
| @effected/yaml | dependency | updated | ^0.32.0 | ^0.33.0 |

[#515][#515]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#515]: https://github.com/savvy-web/silk-sync-action/pull/515

## 1.4.56

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.1.7 | 4.2.0 |
| @effected/config-file | dependency | updated | ^0.35.0 | ^0.36.0 |
| @effected/github | dependency | updated | ^0.35.0 | ^0.36.0 |
| @effected/github-actions | dependency | updated | ^0.38.10 | ^0.39.0 |
| @effected/glob | dependency | updated | ^0.23.2 | ^0.24.0 |
| @effected/jsonc | dependency | updated | ^0.25.0 | ^0.26.0 |
| @effected/toml | dependency | updated | ^0.22.0 | ^0.23.0 |
| @effected/walker | dependency | updated | ^0.33.0 | ^0.34.0 |
| @effected/yaml | dependency | updated | ^0.31.0 | ^0.32.0 |
| effect | dependency | updated | 4.1.7 | 4.2.0 |

## 1.4.55

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github | dependency | updated | ^0.34.1 | ^0.35.0 |
| @effected/github-actions | dependency | updated | ^0.38.8 | ^0.38.10 |
| @effected/glob | dependency | updated | ^0.23.1 | ^0.23.2 |

## 1.4.54

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.1.5 | 4.1.7 |
| @effected/config-file | dependency | updated | ^0.29.0 | ^0.35.0 |
| @effected/github-actions | dependency | updated | ^0.38.1 | ^0.38.8 |
| @effected/toml | dependency | updated | ^0.20.0 | ^0.22.0 |
| @effected/walker | dependency | updated | ^0.30.0 | ^0.33.0 |
| @effected/yaml | dependency | updated | ^0.30.0 | ^0.31.0 |
| effect | dependency | updated | 4.1.5 | 4.1.7 |

## 1.4.53

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.1.5 | 4.1.7 |
| @effected/config-file | dependency | updated | ^0.29.0 | ^0.31.1 |
| @effected/github-actions | dependency | updated | ^0.38.1 | ^0.38.4 |
| @effected/walker | dependency | updated | ^0.30.0 | ^0.32.0 |
| @effected/yaml | dependency | updated | ^0.30.0 | ^0.31.0 |
| effect | dependency | updated | 4.1.5 | 4.1.7 |

## 1.4.52

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github | dependency | updated | ^0.34.0 | ^0.34.1 |
| @effected/github-actions | dependency | updated | ^0.37.0 | ^0.38.1 |
| @effected/glob | dependency | updated | ^0.23.0 | ^0.23.1 |

## 1.4.51

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.36.1 | ^0.37.0 |

## 1.4.50

### Features

- The run log is organized into **Discovery** and **Sync** phases. Each unit of work, including every repository, is its own collapsible step that ends in one result line, such as `✓ acme/api · labels 2 created · 1 setting changed · 1.4s`
- A repository whose sync recorded errors is marked `✗`, with its first error on the result line and its log shown unfolded. The run still continues and reports it in the outputs as before
- A closed or missing project is reported once, as a warning on the `Resolve projects` step

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.1.4 | 4.1.5 |
| @effected/github | dependency | updated | ^0.33.0 | ^0.34.0 |
| @effected/github-actions | dependency | updated | ^0.35.0 | ^0.36.1 |
| effect | dependency | updated | 4.1.4 | 4.1.5 |

## 1.4.49

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.28.0 | ^0.29.0 |
| @effected/github | dependency | updated | ^0.32.1 | ^0.33.0 |
| @effected/github-actions | dependency | updated | ^0.34.0 | ^0.35.0 |
| @effected/glob | dependency | updated | ^0.22.0 | ^0.23.0 |
| @effected/walker | dependency | updated | ^0.29.0 | ^0.30.0 |

## 1.4.48

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.33.2 | ^0.34.0 |

## 1.4.47

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.27.1 | ^0.28.0 |
| @effected/github-actions | dependency | updated | ^0.33.1 | ^0.33.2 |
| @effected/glob | dependency | updated | ^0.21.0 | ^0.22.0 |
| @effected/walker | dependency | updated | ^0.28.0 | ^0.29.0 |

## 1.4.46

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.1.3 | 4.1.4 |
| effect | dependency | updated | 4.1.3 | 4.1.4 |

## 1.4.45

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.27.0 | ^0.27.1 |
| @effected/github | dependency | updated | ^0.32.0 | ^0.32.1 |
| @effected/github-actions | dependency | updated | ^0.33.0 | ^0.33.1 |
| @effected/walker | dependency | updated | ^0.27.0 | ^0.28.0 |

## 1.4.44

### Build System

- Build the action with `effected action build` from an `[action]` table in `effected.toml`, replacing the deprecated `@savvy-web/github-action-builder`. The bundles are about 65 kB smaller per entry and the action runs as before [#462][#462]

* Generate `silk.config.schema.json` with `effected schema build`, and gate it in CI with `effected schema check`. The file stays at the same URL and accepts the same configs. It now carries an `$id`, keeps its definitions under `$defs`, and shows the "Silk Sync Configuration" title on the config object itself [#462][#462]

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ~4.1.2 | 4.1.3 |
| @effected/config-file | dependency | updated | ^0.24.0 | ^0.27.0 |
| @effected/github | dependency | updated | ^0.28.0 | ^0.32.0 |
| @effected/github-actions | dependency | updated | ^0.31.0 | ^0.33.0 |
| @effected/glob | dependency | updated | ^0.18.0 | ^0.21.0 |
| @effected/jsonc | dependency | updated | ^0.23.0 | ^0.25.0 |
| @effected/toml | dependency | updated | ^0.19.0 | ^0.20.0 |
| @effected/walker | dependency | updated | ^0.25.0 | ^0.27.0 |
| @effected/yaml | dependency | updated | ^0.28.0 | ^0.30.0 |
| effect | dependency | updated | ~4.1.2 | 4.1.3 |

[#462][#462]

### Thanks

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#462]: https://github.com/savvy-web/silk-sync-action/pull/462

## 1.4.43

### Refactoring

- Rely on the action runtime for the `Signature` service that signs the GitHub App JWT, instead of wiring it by hand. Token provisioning and revocation behave as before [#459][#459]

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.24.0 | ^0.25.0 |
| @effected/github | dependency | updated | ^0.28.0 | ^0.29.0 |
| @effected/github-actions | dependency | updated | ^0.31.0 | ^0.32.0 |
| @effected/glob | dependency | updated | ^0.18.0 | ^0.19.0 |
| @effected/jsonc | dependency | updated | ^0.23.0 | ^0.24.0 |
| @effected/toml | dependency | updated | ^0.19.0 | ^0.19.1 |
| @effected/walker | dependency | updated | ^0.25.0 | ^0.25.1 |
| @effected/yaml | dependency | updated | ^0.28.0 | ^0.29.0 |

[#459][#459]

### Thanks

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#459]: https://github.com/savvy-web/silk-sync-action/pull/459

## 1.4.42

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ~4.1.1 | ~4.1.2 |
| @effected/config-file | dependency | updated | ^0.23.0 | ^0.24.0 |
| @effected/github | dependency | updated | ^0.27.0 | ^0.28.0 |
| @effected/github-actions | dependency | updated | ^0.30.0 | ^0.31.0 |
| @effected/glob | dependency | updated | ^0.17.0 | ^0.18.0 |
| @effected/jsonc | dependency | updated | ^0.22.0 | ^0.23.0 |
| @effected/toml | dependency | updated | ^0.18.0 | ^0.19.0 |
| @effected/walker | dependency | updated | ^0.24.0 | ^0.25.0 |
| @effected/yaml | dependency | updated | ^0.27.0 | ^0.28.0 |
| effect | dependency | updated | ~4.1.1 | ~4.1.2 |

[#455][#455]

### Thanks

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#455]: https://github.com/savvy-web/silk-sync-action/pull/455

## 1.4.41

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ^4.0.6 | ~4.1.1 |
| @effected/config-file | dependency | updated | ^0.21.0 | ^0.23.0 |
| @effected/github | dependency | updated | ^0.25.1 | ^0.27.0 |
| @effected/github-actions | dependency | updated | ^0.28.2 | ^0.30.0 |
| @effected/glob | dependency | updated | ^0.15.0 | ^0.17.0 |
| @effected/jsonc | dependency | updated | ^0.20.1 | ^0.22.0 |
| @effected/toml | dependency | updated | ^0.16.0 | ^0.18.0 |
| @effected/walker | dependency | updated | ^0.21.0 | ^0.24.0 |
| @effected/yaml | dependency | updated | ^0.25.1 | ^0.27.0 |
| effect | dependency | updated | ^4.0.6 | ~4.1.1 |

[#452][#452]

### Maintenance

- Upgraded the action to Effect 4.1 and the matching `@effected/*` kit releases. The pre and post steps now supply the signature service that `GitHubApp` requires under Effect 4.1. Inputs, outputs, and the token provision and revoke lifecycle are unchanged, and the bundled `dist/` entries were rebuilt. [#452][#452]

### Thanks

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#452]: https://github.com/savvy-web/silk-sync-action/pull/452

## 1.4.40

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ^4.0.6 | ^4.0.7 |
| @effected/config-file | dependency | updated | ^0.21.0 | ^0.22.0 |
| @effected/github | dependency | updated | ^0.25.1 | ^0.26.0 |
| @effected/github-actions | dependency | updated | ^0.28.2 | ^0.29.0 |
| @effected/glob | dependency | updated | ^0.15.0 | ^0.16.0 |
| @effected/jsonc | dependency | updated | ^0.20.1 | ^0.21.0 |
| @effected/toml | dependency | updated | ^0.16.0 | ^0.17.0 |
| @effected/walker | dependency | updated | ^0.21.0 | ^0.22.0 |
| @effected/yaml | dependency | updated | ^0.25.1 | ^0.26.0 |
| effect | dependency | updated | ^4.0.6 | ^4.0.7 |

[#450][#450]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#450]: https://github.com/savvy-web/silk-sync-action/pull/450

## 1.4.39

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.20.1 | ^0.21.0 |
| @effected/github-actions | dependency | updated | ^0.28.1 | ^0.28.2 |
| @effected/glob | dependency | updated | ^0.14.0 | ^0.15.0 |
| @effected/jsonc | dependency | updated | ^0.20.0 | ^0.20.1 |
| @effected/walker | dependency | updated | ^0.20.1 | ^0.21.0 |

[#445][#445]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#445]: https://github.com/savvy-web/silk-sync-action/pull/445

## 1.4.38

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github | dependency | updated | ^0.25.0 | ^0.25.1 |

[#442][#442]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#442]: https://github.com/savvy-web/silk-sync-action/pull/442

## 1.4.37

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.19.1 | ^0.20.1 |
| @effected/github | dependency | updated | ^0.24.0 | ^0.25.0 |
| @effected/github-actions | dependency | updated | ^0.27.0 | ^0.28.1 |
| @effected/walker | dependency | updated | ^0.19.0 | ^0.20.1 |
| @effected/yaml | dependency | updated | ^0.25.0 | ^0.25.1 |

[#435][#435]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#435]: https://github.com/savvy-web/silk-sync-action/pull/435

## 1.4.36

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.18.0 | ^0.19.1 |
| @effected/github | dependency | updated | ^0.23.0 | ^0.24.0 |
| @effected/github-actions | dependency | updated | ^0.25.0 | ^0.27.0 |
| @effected/jsonc | dependency | updated | ^0.19.0 | ^0.20.0 |
| @effected/toml | dependency | updated | ^0.15.0 | ^0.16.0 |
| @effected/yaml | dependency | updated | ^0.23.0 | ^0.25.0 |

[#431][#431]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#431]: https://github.com/savvy-web/silk-sync-action/pull/431

## 1.4.35

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ^4.0.5 | ^4.0.6 |
| @effected/config-file | dependency | updated | ^0.17.0 | ^0.18.0 |
| @effected/github | dependency | updated | ^0.21.0 | ^0.23.0 |
| @effected/github-actions | dependency | updated | ^0.23.1 | ^0.25.0 |
| @effected/glob | dependency | updated | ^0.13.0 | ^0.14.0 |
| @effected/jsonc | dependency | updated | ^0.18.0 | ^0.19.0 |
| @effected/toml | dependency | updated | ^0.14.0 | ^0.15.0 |
| @effected/walker | dependency | updated | ^0.18.0 | ^0.19.0 |
| @effected/yaml | dependency | updated | ^0.22.0 | ^0.23.0 |
| effect | dependency | updated | ^4.0.5 | ^4.0.6 |

[#428][#428]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#428]: https://github.com/savvy-web/silk-sync-action/pull/428

## 1.4.34

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.23.0 | ^0.23.1 |

[#425][#425]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#425]: https://github.com/savvy-web/silk-sync-action/pull/425

## 1.4.33

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ^4.0.3 | ^4.0.5 |
| @effected/config-file | dependency | updated | ^0.15.0 | ^0.17.0 |
| @effected/github | dependency | updated | ^0.19.0 | ^0.21.0 |
| @effected/github-actions | dependency | updated | ^0.21.0 | ^0.23.0 |
| @effected/glob | dependency | updated | ^0.11.0 | ^0.13.0 |
| @effected/jsonc | dependency | updated | ^0.16.0 | ^0.18.0 |
| @effected/toml | dependency | updated | ^0.12.0 | ^0.14.0 |
| @effected/walker | dependency | updated | ^0.16.0 | ^0.18.0 |
| @effected/yaml | dependency | updated | ^0.20.0 | ^0.22.0 |
| effect | dependency | updated | ^4.0.3 | ^4.0.5 |

[#420][#420]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#420]: https://github.com/savvy-web/silk-sync-action/pull/420

## 1.4.32

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ^4.0.2 | ^4.0.3 |
| @effected/config-file | dependency | updated | ^0.14.2 | ^0.15.0 |
| @effected/github | dependency | updated | ^0.17.0 | ^0.19.0 |
| @effected/github-actions | dependency | updated | ^0.20.3 | ^0.21.0 |
| @effected/glob | dependency | updated | ^0.10.0 | ^0.11.0 |
| @effected/jsonc | dependency | updated | ^0.15.1 | ^0.16.0 |
| @effected/toml | dependency | updated | ^0.11.1 | ^0.12.0 |
| @effected/walker | dependency | updated | ^0.15.0 | ^0.16.0 |
| @effected/yaml | dependency | updated | ^0.19.1 | ^0.20.0 |
| effect | dependency | updated | ^4.0.2 | ^4.0.3 |

[#411][#411]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#411]: https://github.com/savvy-web/silk-sync-action/pull/411

## 1.4.31

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github | dependency | updated | ^0.16.0 | ^0.17.0 |
| @effected/github-actions | dependency | updated | ^0.20.2 | ^0.20.3 |

[#406][#406]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#406]: https://github.com/savvy-web/silk-sync-action/pull/406

## 1.4.30

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github | dependency | updated | ^0.15.1 | ^0.16.0 |
| @effected/github-actions | dependency | updated | ^0.20.1 | ^0.20.2 |

[#403][#403]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#403]: https://github.com/savvy-web/silk-sync-action/pull/403

## 1.4.29

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ^4.0.1 | ^4.0.2 |
| @effected/github-actions | dependency | updated | ^0.20.0 | ^0.20.1 |
| effect | dependency | updated | ^4.0.1 | ^4.0.2 |

[#396][#396]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#396]: https://github.com/savvy-web/silk-sync-action/pull/396

## 1.4.28

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | ^4.0.0 | ^4.0.1 |
| @effected/config-file | dependency | updated | ^0.14.0 | ^0.14.2 |
| @effected/github | dependency | updated | ^0.15.0 | ^0.15.1 |
| @effected/jsonc | dependency | updated | ^0.15.0 | ^0.15.1 |
| @effected/toml | dependency | updated | ^0.11.0 | ^0.11.1 |
| @effected/yaml | dependency | updated | ^0.19.0 | ^0.19.1 |
| effect | dependency | updated | ^4.0.0 | ^4.0.1 |

[#391][#391]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#391]: https://github.com/savvy-web/silk-sync-action/pull/391

## 1.4.27

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.0.0-rc.118 | ^4.0.0 |
| @effected/config-file | dependency | updated | ^0.13.0 | ^0.14.0 |
| @effected/github | dependency | updated | ^0.14.0 | ^0.15.0 |
| @effected/github-actions | dependency | updated | ^0.19.0 | ^0.20.0 |
| @effected/glob | dependency | updated | ^0.9.0 | ^0.10.0 |
| @effected/jsonc | dependency | updated | ^0.14.0 | ^0.15.0 |
| @effected/toml | dependency | updated | ^0.10.0 | ^0.11.0 |
| @effected/walker | dependency | updated | ^0.13.0 | ^0.15.0 |
| @effected/yaml | dependency | updated | ^0.18.0 | ^0.19.0 |
| effect | dependency | updated | 4.0.0-rc.118 | ^4.0.0 |

[#382][#382]

### Thanks

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#382]: https://github.com/savvy-web/silk-sync-action/pull/382

## 1.4.26

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.13.0 | ^0.13.1 |
| @effected/github-actions | dependency | updated | ^0.19.0 | ^0.19.1 |
| @effected/walker | dependency | updated | ^0.13.0 | ^0.14.0 |

[#368][#368]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#368]: https://github.com/savvy-web/silk-sync-action/pull/368

## 1.4.25

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.18.1 | ^0.19.0 |

[#360][#360]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#360]: https://github.com/savvy-web/silk-sync-action/pull/360

## 1.4.24

### Bug Fixes

- Keeps the published `silk.config.schema.json` as strict as before the Effect `4.0.0-rc.118` upgrade, which would otherwise have loosened it.

- Label `color` keeps its six-digit hex `pattern`, so editors still flag an invalid color

- Config objects stay closed (`additionalProperties: false`), so editors still flag misspelled keys

- Length and pattern constraints now sit directly on each property instead of inside single-entry `allOf` wrappers; what the schema accepts is unchanged [#355][#355]

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.0.0-rc.117 | 4.0.0-rc.118 |
| @effected/config-file | dependency | updated | ^0.12.0 | ^0.13.0 |
| @effected/github | dependency | updated | ^0.13.0 | ^0.14.0 |
| @effected/github-actions | dependency | updated | ^0.17.0 | ^0.18.1 |
| @effected/glob | dependency | updated | ^0.8.0 | ^0.9.0 |
| @effected/jsonc | dependency | updated | ^0.13.0 | ^0.14.0 |
| @effected/toml | dependency | updated | ^0.9.0 | ^0.10.0 |
| @effected/walker | dependency | updated | ^0.12.0 | ^0.13.0 |
| @effected/yaml | dependency | updated | ^0.17.0 | ^0.18.0 |
| effect | dependency | updated | 4.0.0-rc.117 | 4.0.0-rc.118 |

[#355][#355]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#355]: https://github.com/savvy-web/silk-sync-action/pull/355

## 1.4.23

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.16.1 | ^0.17.0 |

[#351][#351]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#351]: https://github.com/savvy-web/silk-sync-action/pull/351

## 1.4.22

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github | dependency | updated | ^0.12.0 | ^0.13.0 |
| @effected/github-actions | dependency | updated | ^0.16.0 | ^0.16.1 |

[#344][#344]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#344]: https://github.com/savvy-web/silk-sync-action/pull/344

## 1.4.21

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.0.0-rc.116 | 4.0.0-rc.117 |
| @effected/config-file | dependency | updated | ^0.11.0 | ^0.12.0 |
| @effected/github | dependency | updated | ^0.11.0 | ^0.12.0 |
| @effected/github-actions | dependency | updated | ^0.14.0 | ^0.16.0 |
| @effected/glob | dependency | updated | ^0.7.0 | ^0.8.0 |
| @effected/jsonc | dependency | updated | ^0.12.0 | ^0.13.0 |
| @effected/toml | dependency | updated | ^0.8.0 | ^0.9.0 |
| @effected/walker | dependency | updated | ^0.10.0 | ^0.12.0 |
| @effected/yaml | dependency | updated | ^0.16.0 | ^0.17.0 |
| effect | dependency | updated | 4.0.0-rc.116 | 4.0.0-rc.117 |

[#339][#339]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#339]: https://github.com/savvy-web/silk-sync-action/pull/339

## 1.4.20

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.0.0-rc.115 | 4.0.0-rc.116 |
| @effected/config-file | dependency | updated | ^0.10.1 | ^0.11.0 |
| @effected/github | dependency | updated | ^0.10.2 | ^0.11.0 |
| @effected/github-actions | dependency | updated | ^0.13.4 | ^0.14.0 |
| effect | dependency | updated | 4.0.0-rc.115 | 4.0.0-rc.116 |

[#334][#334]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#334]: https://github.com/savvy-web/silk-sync-action/pull/334

## 1.4.19

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.13.3 | ^0.13.4 |

[#330][#330]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#330]: https://github.com/savvy-web/silk-sync-action/pull/330

## 1.4.18

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.10.0 | ^0.10.1 |
| @effected/github | dependency | updated | ^0.10.1 | ^0.10.2 |
| @effected/github-actions | dependency | updated | ^0.13.2 | ^0.13.3 |

[#325][#325]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#325]: https://github.com/savvy-web/silk-sync-action/pull/325

## 1.4.17

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.13.1 | ^0.13.2 |

[#316][#316]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#316]: https://github.com/savvy-web/silk-sync-action/pull/316

## 1.4.16

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.13.0 | ^0.13.1 |

[#313][#313]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#313]: https://github.com/savvy-web/silk-sync-action/pull/313

## 1.4.15

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.9.0 | ^0.10.0 |

[#302][#302]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#302]: https://github.com/savvy-web/silk-sync-action/pull/302

## 1.4.14

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.12.0 | ^0.13.0 |

[#297][#297]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#297]: https://github.com/savvy-web/silk-sync-action/pull/297

## 1.4.13

### Maintenance

- Upgrades core kit. [#294][#294]

### Thanks

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#294]: https://github.com/savvy-web/silk-sync-action/pull/294

## 1.4.12

### Maintenance

- Bumps effected kit to the latest version.

### Thanks

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

## 1.4.11

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform-node | dependency | updated | 4.0.0-rc.109 | 4.0.0-rc.112 |
| @effected/config-file | dependency | updated | ^0.5.2 | ^0.6.0 |
| @effected/github | dependency | updated | ^0.8.0 | ^0.9.0 |
| @effected/github-actions | dependency | updated | ^0.10.2 | ^0.11.0 |
| effect | dependency | updated | 4.0.0-rc.109 | 4.0.0-rc.112 |

[#283][#283]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#283]: https://github.com/savvy-web/silk-sync-action/pull/283

## 1.4.10

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github-actions | dependency | updated | ^0.10.1 | ^0.10.2 |

[#270][#270]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#270]: https://github.com/savvy-web/silk-sync-action/pull/270

## 1.4.9

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/config-file | dependency | updated | ^0.5.1 | ^0.5.2 |
| @effected/github-actions | dependency | updated | ^0.10.0 | ^0.10.1 |

[#236][#236]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#236]: https://github.com/savvy-web/silk-sync-action/pull/236

## 1.4.8

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/github | dependency | updated | ^0.7.0 | ^0.8.0 |
| @effected/github-actions | dependency | updated | ^0.9.2 | ^0.10.0 |

[#228][#228]

### Thanks

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#228]: https://github.com/savvy-web/silk-sync-action/pull/228

## 1.4.7

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/config-file | dependency | updated | ^0.5.0 | ^0.5.1 | [#223][#223] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#223]: https://github.com/savvy-web/silk-sync-action/pull/223

## 1.4.6

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/github-actions | dependency | updated | ^0.9.1 | ^0.9.2 | [#206][#206] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#206]: https://github.com/savvy-web/silk-sync-action/pull/206

## 1.4.5

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/github | dependency | updated | ^0.6.0 | ^0.7.0 |  |
  | @effected/github-actions | dependency | updated | ^0.9.0 | ^0.9.1 | [#203][#203] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#203]: https://github.com/savvy-web/silk-sync-action/pull/203

## 1.4.4

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/github | dependency | updated | ^0.5.0 | ^0.6.0 |  |
  | @effected/github-actions | dependency | updated | ^0.8.0 | ^0.9.0 | [#200][#200] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#200]: https://github.com/savvy-web/silk-sync-action/pull/200

## 1.4.3

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effect/platform-node | dependency | updated | 4.0.0-beta.107 | 4.0.0-rc.109 |  |
  | @effected/config-file | dependency | updated | ^0.4.2 | ^0.5.0 |  |
  | @effected/github | dependency | updated | ^0.4.3 | ^0.5.0 |  |
  | @effected/github-actions | dependency | updated | ^0.7.0 | ^0.8.0 |  |
  | effect | dependency | updated | 4.0.0-beta.107 | 4.0.0-rc.109 | [#197][#197] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#197]: https://github.com/savvy-web/silk-sync-action/pull/197

## 1.4.2

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/config-file | dependency | updated | ^0.4.1 | ^0.4.2 | [#194][#194] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#194]: https://github.com/savvy-web/silk-sync-action/pull/194

## 1.4.1

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/github | dependency | updated | ^0.4.2 | ^0.4.3 | [#189][#189] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#189]: https://github.com/savvy-web/silk-sync-action/pull/189

## 1.4.0

### Bug Fixes

- A repository whose settings update or project sync failed no longer reports success. `syncRepo` previously determined `success` from repo-read and label errors only, so a settings PATCH rejected by org policy, a failed project link, an unresolved (missing or closed) project, a failed open-issue listing, or a failed project item add all left the repository — and therefore the action's `success` output and step summary — green.

  Every one of those failures is now recorded as a structured error on the repository result (`target: "settings"` or `target: "project"`, with an `operation` of `update`, `resolve`, `link`, `list-issues` or `add-item`) and folded into the success determination.

  **Behavior change:** runs that previously reported `success: "true"` despite partial failures now report `success: "false"`, and `repos-failed` counts those repositories. Consumers branching on the `success` output will start seeing the truthful value. Dry runs and "already linked" / "already present" outcomes are unaffected — they record no errors. [#185][#185]

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/github | dependency | updated | ^0.4.1 | ^0.4.2 |  |
  | @effected/github-actions | dependency | updated | ^0.6.1 | ^0.7.0 | [#185][#185] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

### Patch Changes

Thanks to [@savvy-web-bot](https://github.com/apps/savvy-web-bot) for their contributions!

[#185]: https://github.com/savvy-web/silk-sync-action/pull/185

## 1.3.2

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/config-file | dependency | updated | ^0.3.1 | ^0.4.1 |  |
  | @effected/github | dependency | updated | ^0.3.0 | ^0.4.1 |  |
  | @effected/github-actions | dependency | updated | ^0.6.0 | ^0.6.1 | [#179][#179] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#179]: https://github.com/savvy-web/silk-sync-action/pull/179

## 1.3.1

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effected/config-file | dependency | updated | ^0.3.0 | ^0.3.1 | [#176][#176] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#176]: https://github.com/savvy-web/silk-sync-action/pull/176

## 1.3.0

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effected/pnpm-plugin-effect | config | updated | 0.3.2 | 0.4.0 |
| @effect/platform-node | dependency | updated | 4.0.0-beta.101 | 4.0.0-beta.107 |
| @effected/config-file | dependency | updated | 0.2.1 | 0.3.0 |
| @effected/github | dependency | updated | 0.2.3 | 0.3.0 |
| @effected/github-actions | dependency | updated | 0.5.1 | 0.6.0 |
| effect | dependency | updated | 4.0.0-beta.101 | 4.0.0-beta.107 |
| @savvy-web/github-action-builder | devDependency | updated | 2.2.2 | 2.2.3 |
| @savvy-web/silk | devDependency | updated | 3.4.0 | 3.5.2 |
| @vitest-agent/plugin | devDependency | updated | 2.0.13 | 2.0.16 |

### Maintenance

- Adopts the `effect@4.0.0-beta.107` coordinated release wave. The action's observable contract is unchanged — inputs, outputs, `action.yml`, the three-phase token lifecycle, the step summary and the per-repo error semantics all behave exactly as before.
  - Domain errors now use `Schema.TaggedError`, which `beta.107` restored as the name for the construct previously called `Schema.TaggedErrorClass`. `DiscoveryError` and `InvalidInputError` keep identical shapes and messages.
  - The published `silk.config.schema.json` names the shared optional-boolean union `OptionalBoolean` instead of leaving it to the compiler-generated key `Union_`. `beta.107` began hoisting any structurally identical anonymous subschema that occurs three or more times into a shared definition, so the repository-settings booleans are now emitted once and referenced by `$ref`. The schema validates exactly the same documents as before — inflating the references yields a byte-identical schema — but the definition key is now stable and meaningful in editor tooltips rather than a generated placeholder that could shift between releases. [#170][#170]

### Minor Changes

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#170]: https://github.com/savvy-web/silk-sync-action/pull/170

## 1.2.0

### Features

- ### Ported to the `@effected` kit
  This action's Effect-based runtime foundation has moved off the deprecated `@savvy-web/github-action-effects@3` package onto `@effected/github-actions`, `@effected/github`, and `@effected/config-file`, running on `effect@4.0.0-beta.101`.

  The action's consumer-facing contract is unchanged: all inputs and outputs, the three-phase pre/main/post lifecycle, and the generated `silk.config.schema.json` are identical. No workflow using this action needs to change anything.
  ### Wider `repos` input parsing
  The `repos` input now parses through a shared list parser that is a strict superset of the previous newline-splitting behavior. Every input that worked before still works identically. In addition to one repo per line, the input now also accepts:
  - Bullet-prefixed lines (`- owner/repo`)
  - Comma-separated values
  - A JSON array of strings

### Performance

- Reduced bundled action size: `dist/main.js` from 487 kB to 416 kB, `dist/pre.js` and `dist/post.js` from 468 kB to 284 kB [#164][#164]

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @savvy-web/github-action-effects | dependency | removed | ^3.1.0 | — |  |
  | @effected/config-file | dependency | added | — | ^0.2.1 |  |
  | @effected/github | dependency | added | — | ^0.2.3 |  |
  | @effected/github-actions | dependency | added | — | ^0.5.1 | [#164][#164] Thanks [@spencerbeggs](https://github.com/spencerbeggs)! |

### Patch Changes

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#164]: https://github.com/savvy-web/silk-sync-action/pull/164

## 1.1.3

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @savvy-web/github-action-effects | dependency | updated | ^3.0.5 | ^3.1.0 | [#150][#150] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#150]: https://github.com/savvy-web/silk-sync-action/pull/150

## 1.1.2

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effect/platform-node | dependency | updated | 4.0.0-beta.99 | 4.0.0-beta.101 |  |
  | @savvy-web/github-action-effects | dependency | updated | ^3.0.4 | ^3.0.5 |  |
  | effect | dependency | updated | 4.0.0-beta.99 | 4.0.0-beta.101 | [#147][#147] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#147]: https://github.com/savvy-web/silk-sync-action/pull/147

## 1.1.1

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @effect/platform-node | dependency | updated | 4.0.0-beta.98 | 4.0.0-beta.99 |  |
  | @savvy-web/github-action-effects | dependency | updated | ^3.0.1 | ^3.0.4 |  |
  | effect | dependency | updated | 4.0.0-beta.98 | 4.0.0-beta.99 | [#140][#140] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#140]: https://github.com/savvy-web/silk-sync-action/pull/140

## 1.1.0

### Refactoring

- Migrates the entire action runtime to Effect v4. Schema definitions were rewritten against the v4 API surface — `Schema.Literals` for enumerated unions, `.check(...)` filters in place of `.pipe(Schema.filter)`, and `Schema.TaggedErrorClass` for typed errors. Layer wiring moved to `effect/unstable/http` and `NodeServices.layer`. The build-time JSON Schema generator (`lib/scripts/generate-schema.ts`) was ported to the v4 emitter (`toDocumentDraft07`/`toJsonSchemaDocument`); the generated `silk.config.schema.json` shape shifted accordingly — draft-07 `definitions` + `$ref` with nullable fields expressed as `anyOf[T, null]`. Discovery, sync, and reporting logic are otherwise unchanged. The action's `action.yml` inputs and outputs are unchanged.

### Build System

- Production bundles shrank from \~780 kB to \~487 kB per entry point (`dist/pre.js`, `dist/main.js`, `dist/post.js`). All 43 tests pass; the build is clean. [#130][#130]

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @effect/platform | dependency | removed | ^0.96.3 | — |
| @effect/platform-node | dependency | updated | ^0.96.3 | 4.0.0-beta.98 |
| @savvy-web/github-action-effects | dependency | updated | ^2.4.0 | ^3.0.1 |
| effect | dependency | updated | ^3.22.0 | 4.0.0-beta.98 |
| @savvy-web/github-action-builder | devDependency | updated | ^1.1.2 | ^2.0.2 |
| @savvy-web/silk | devDependency | updated | ^2.4.4 | ^3.0.2 |
| @vitest-agent/plugin | devDependency | updated | ^1.1.9 | ^2.0.0 |

- `effect` and `@effect/platform-node` now resolve through `catalog:effect`; `@effect/platform` is dropped because its modules moved into `effect` core.

### Minor Changes

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#130]: https://github.com/savvy-web/silk-sync-action/pull/130

## 1.0.11

### Dependencies

- | Dependency | Type | Action | From | To |  |
  | --- | --- | --- | --- | --- | --- |
  | @savvy-web/github-action-effects | dependency | updated | ^2.3.7 | ^2.4.0 | [#114][#114] Thanks [@savvy-web-bot](https://github.com/apps/savvy-web-bot)! |

[#114]: https://github.com/savvy-web/silk-sync-action/pull/114

## 1.0.10

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @savvy-web/github-action-builder | devDependency | updated | ^1.0.3 | ^1.1.0 |
| @savvy-web/silk | devDependency | updated | ^1.3.11 | ^2.0.0 |
| @changesets/cli | devDependency | added | — | ^3.0.0-next.8 |

- `@savvy-web/silk` 2.0.0 brings silk-effects 3.0.0 (changesets v3 `next` engine). `@changesets/cli` is now declared explicitly to satisfy silk's new peer range. No source changes required — this action uses no silk-effects surfaces and the bundled output is unchanged. [#107][#107]

### Patch Changes

Thanks to [@spencerbeggs](https://github.com/spencerbeggs) for their contributions!

[#107]: https://github.com/savvy-web/silk-sync-action/pull/107

## 1.0.9

### Dependencies

| Dependency | Type | Action | From | To |
| --- | --- | --- | --- | --- |
| @savvy-web/github-action-effects | dependency | updated | ^2.3.3 | ^2.3.5 |

## 1.0.8

### Bug Fixes

- [`292ee7a`](https://github.com/savvy-web/silk-sync-action/commit/292ee7aaad6d6eacc3b7f5ed21caa6179372ae12) Explicitly declare `@types/node` version.

## 1.0.7

### Dependencies

- [`14b047b`](https://github.com/savvy-web/silk-sync-action/commit/14b047b7425677f020b9038453b22ec773f6cea7) \| Dependency \| Type \| Action \| From \| To \|
  \| :------------------------------- \| :------------ \| :------ \| :----- \| :----- \|
  \| @savvy-web/github-action-effects \| dependency \| updated \| ^2.3.1 \| ^2.3.3 \|
  \| @savvy-web/github-action-builder \| devDependency \| updated \| ^0.8.0 \| ^1.0.1 \|
  \| @savvy-web/silk \| devDependency \| updated \| ^1.3.4 \| ^1.3.5 \|

## 1.0.6

### Dependencies

- | [`7a5b088`](https://github.com/savvy-web/silk-sync-action/commit/7a5b0887f354372ca254d4b51479e3ac80b06ce4) | Dependency | Type | Action | From | To |
  | :-- | :-- | :-- | :-- | :-- | --- |
  | @savvy-web/github-action-effects | dependency | updated | ^2.3.0 | ^2.3.1 |  |
  | @savvy-web/silk | devDependency | updated | ^1.3.3 | ^1.3.4 |  |

## 1.0.5

### Dependencies

- | [`1517343`](https://github.com/savvy-web/silk-sync-action/commit/1517343414d80b4dd023d518e47a63717a5dd820) | Dependency | Type | Action | From | To |
  | :-- | :-- | :-- | :-- | :-- | --- |
  | @effect/platform | dependency | updated | ^0.96.1 | ^0.96.2 |  |
  | effect | dependency | updated | ^3.21.3 | ^3.21.4 |  |
  | @savvy-web/github-action-effects | dependency | updated | ^2.1.4 | ^2.3.0 |  |
  | @savvy-web/github-action-builder | devDependency | updated | ^0.7.8 | ^0.8.0 |  |
  | @savvy-web/silk | devDependency | updated | ^1.0.0 | ^1.3.3 |  |
  | @savvy-web/vitest | devDependency | updated | ^1.5.0 | ^1.6.0 |  |

## 1.0.4

### Dependencies

- | [`c14eda9`](https://github.com/savvy-web/silk-sync-action/commit/c14eda9b6106a15b29bbcfff2d7ef6d735bce496) | Dependency | Type | Action | From | To |
  | :-- | :-- | :-- | :-- | :-- | --- |
  | @savvy-web/github-action-effects | dependency | updated | ^2.1.3 | ^2.1.4 |  |
  | @savvy-web/github-action-builder | devDependency | updated | ^0.7.6 | ^0.7.8 |  |
  | @savvy-web/silk | devDependency | updated | ^0.4.0 | ^0.4.2 |  |
  | @savvy-web/vitest | devDependency | updated | ^1.4.0 | ^1.5.0 |  |

* | [`c87645d`](https://github.com/savvy-web/silk-sync-action/commit/c87645d280260f66c1cc0374db382000e21bd717) | Dependency | Type | Action | From | To |
  | :-- | :-- | :-- | :-- | :-- | --- |
  | @effect/platform-node | dependency | updated | ^0.106.0 | ^0.107.0 |  |
  | effect | dependency | updated | ^3.21.2 | ^3.21.3 |  |
  | @savvy-web/silk | devDependency | updated | ^0.4.2 | ^1.0.0 |  |

## 1.0.3

### Other

- [`daf4b41`](https://github.com/savvy-web/silk-sync-action/commit/daf4b4138bdd0d5e7f6c5c9b844bb42147d92147) Upgrade to silk-release-action@v2.

## 1.0.2

### Other

- [`61270e0`](https://github.com/savvy-web/silk-sync-action/commit/61270e044188f8208e9f0433e26073ad1a732758) Upgrade to `@savvy-web/silk` dependency system

## 1.0.1

### Dependencies

- | [`b4e4c93`](https://github.com/savvy-web/silk-sync-action/commit/b4e4c93f3604610999e62abdfd75e1e1fb1800e1) | Dependency | Type | Action | From | To |
  | :-- | :-- | :-- | :-- | :-- | --- |
  | @savvy-web/github-action-effects | dependency | updated | ^2.0.1 | ^2.0.2 |  |
  | @savvy-web/github-action-builder | devDependency | updated | ^0.7.1 | ^0.7.2 |  |

## 1.0.0

### Breaking Changes

- [`0a11d7d`](https://github.com/savvy-web/silk-sync-action/commit/0a11d7dea552f1bb5a3b1db6a45d761636cf9034) ### Input `app-id` renamed to `app-client-id`

The action input previously named `app-id` is now `app-client-id`. Workflows that pass the GitHub App identifier must update their `with:` block.

```yaml
# Before
- uses: savvy-web/silk-sync-action@v0
  with:
    app-id: ${{ vars.APP_CLIENT_ID }}

# After
- uses: savvy-web/silk-sync-action@v1
  with:
    app-client-id: ${{ secrets.APP_ID }}
```

### Features

- [`0a11d7d`](https://github.com/savvy-web/silk-sync-action/commit/0a11d7dea552f1bb5a3b1db6a45d761636cf9034) ### New scalar outputs

Four scalar outputs are now emitted alongside the existing `results` JSON output:

| Output | Type | Description |
| :-- | :-- | :-- |
| `success` | `"true"` / `"false"` | Whether all repositories synced without error |
| `repos-total` | number string | Total repositories discovered |
| `repos-succeeded` | number string | Repositories synced successfully |
| `repos-failed` | number string | Repositories that encountered errors |

```yaml
- id: sync
  uses: savvy-web/silk-sync-action@v1
  with:
    app-client-id: ${{ vars.APP_CLIENT_ID }}
    app-private-key: ${{ secrets.APP_PRIVATE_KEY }}

- name: Check results
  run: echo "Synced ${{ steps.sync.outputs.repos-succeeded }} / ${{ steps.sync.outputs.repos-total }}"
```

### Inputs `log-level` and `skip-token-revoke` removed

These inputs are no longer accepted. Remove them from any `with:` block — passing unknown inputs to a GitHub Action does not cause a failure, but the values are now silently ignored.

### Resilient GitHub API client

The underlying API client now automatically retries on `429` (rate-limit) and `5xx` (server error) responses with exponential backoff. No configuration required.

### GitHub App token lifecycle via `GitHubToken`

Token provisioning, permission verification, and revocation are now managed by `@savvy-web/github-action-effects` v2 `GitHubToken`. The `post` phase revokes the token exactly as before, and the revocation is now skipped automatically if provisioning failed — eliminating the previous `skip-token-revoke` workaround.

## 0.1.4

### Dependencies

- | [`612d2b7`](https://github.com/savvy-web/silk-sync-action/commit/612d2b7d624c4964c1bf4f35aa4b893e84c48d72) | Dependency | Type | Action | From | To |
  | :-- | :-- | :-- | :-- | :-- | --- |
  | @savvy-web/changesets | dependency | updated | ^0.4.2 | ^0.5.3 |  |
  | @savvy-web/commitlint | dependency | updated | ^0.4.0 | ^0.4.2 |  |
  | @savvy-web/github-action-builder | dependency | updated | ^0.2.1 | ^0.4.0 |  |
  | @savvy-web/lint-staged | dependency | updated | ^0.5.0 | ^0.6.1 |  |
  | @savvy-web/vitest | dependency | updated | ^0.2.0 | ^0.2.2 |  |

* | [`bac8b5c`](https://github.com/savvy-web/silk-sync-action/commit/bac8b5cbb4e94a716b478bd4261c181b2a1b608e) | Dependency | Type | Action | From | To |
  | :-- | :-- | :-- | :-- | :-- | --- |
  | @savvy-web/changesets | devDependency | updated | ^0.5.3 | ^0.7.0 |  |
  | @savvy-web/commitlint | devDependency | updated | ^0.4.2 | ^0.4.3 |  |
  | @savvy-web/github-action-builder | devDependency | updated | ^0.4.0 | ^0.6.0 |  |
  | @savvy-web/lint-staged | devDependency | updated | ^0.6.1 | ^0.6.4 |  |
  | @savvy-web/vitest | devDependency | updated | ^0.2.2 | ^1.0.1 |  |

## 0.1.3

### Dependencies

- [`2a68201`](https://github.com/savvy-web/silk-sync-action/commit/2a6820132474782317b449d50f2351ae048f12ad) @savvy-web/changesets: ^0.1.1 → ^0.4.1
- @savvy-web/commitlint: ^0.3.3 → ^0.4.0
- @savvy-web/github-action-builder: ^0.1.4 → ^0.2.0
- @savvy-web/lint-staged: ^0.4.5 → ^0.5.0
- @savvy-web/vitest: ^0.1.0 → ^0.2.0

## 0.1.2

### Features

- [`a64f68e`](https://github.com/savvy-web/silk-sync-action/commit/a64f68e42f250f53fb5152b7e128f31a1695f1b7) Supports @savvy-web/vitest

## 0.1.1

### Patch Changes

- 1938248: ## Features

  - Support for @savvy-web/changesets

- b949191: Update dependencies:

  **Dependencies:**

  - @savvy-web/commitlint: ^0.3.1 → ^0.3.2

- 4f26108: ## Dependencies

  - @savvy-web/lint-staged: ^0.3.2 → ^0.4.0

## 0.1.0

### Minor Changes

- 3f73aed: Initial implementation of the Silk Sync Action, migrated from an inline
  `actions/github-script` workflow to a compiled TypeScript GitHub Action.
  ### Three-phase action execution
  - **Pre step** (`src/pre.ts`): Parses action inputs, generates a GitHub App
    installation token, loads and validates the silk config file, and saves state
    for subsequent steps.
  - **Main step** (`src/main.ts`): Discovers target repositories, syncs labels,
    repository settings, and GitHub Projects V2 linking, then generates console
    and summary reports.
  - **Post step** (`src/post.ts`): Revokes the installation token and logs
    total run duration.

  ### Repository discovery
  Two combinable discovery modes (union):
  - **Custom properties**: Discovers repos via GitHub org custom properties with
    AND logic across multiple key=value pairs.
  - **Explicit repos**: Accepts a multiline list of repository names for personal
    accounts or orgs without custom properties.

  ### Sync capabilities
  - **Labels**: Creates, updates, and optionally removes labels to match config.
    Case-insensitive matching with color and description enforcement.
  - **Settings**: Enforces repository settings (merge strategies, wiki, issues,
    projects, discussions, auto-merge, branch deletion, signoff requirements).
  - **Projects**: Links repositories to GitHub Projects V2 via GraphQL, with
    optional backfill of open issues and pull requests as project items.

  ### Effect-TS architecture
  - Type-safe error handling with `Schema.TaggedError` and error accumulation
    (per-repo failures do not halt the run).
  - Dependency injection via `Context.Tag` services (`GitHubRestClient`,
    `GitHubGraphQLClient`) with `Layer`-based composition.
  - Entry points use `NodeRuntime.runMain` from `@effect/platform-node`.
  - All domain types defined as Effect Schemas with runtime validation.

  ### Build and tooling
  - Bundled with `@vercel/ncc` via `@savvy-web/github-action-builder` producing
    `dist/pre.js`, `dist/main.js`, `dist/post.js`.
  - Turbo build pipeline: `types:check` -> `generate:schema` -> `build:prod`.
  - JSON Schema (`silk.config.schema.json`) generated from Effect Schema at build
    time for config file editor support.
  - `action.yml` validated via `github-action-builder validate`.

  ### Testing
  - 116 tests across 12 test files covering schemas, config loading, input
    parsing, label sync, settings sync, project sync, discovery, rate limiting,
    and reporting.
  - All library modules at 80%+ coverage.

  ### Documentation
  - Full README with usage examples, inputs/outputs tables, and configuration
    guide.
  - Architecture design doc at `.claude/design/silk-sync-action/architecture.md`.
  - CONTRIBUTING.md and SECURITY.md updated for this project.

## 0.0.1

### Patch Changes

- ae454d3: Update dependencies:

  **Dependencies:**
  - @savvy-web/commitlint: ^0.2.0 → ^0.2.1
  - @savvy-web/lint-staged: ^0.1.3 → ^0.2.1
  - @savvy-web/rslib-builder: ^0.11.0 → ^0.12.0
