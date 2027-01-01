# Changelog

All notable changes to this project will be documented in this file.


## Unreleased

- chore: update github.com/bborbe/cqrs to v0.6.22, github.com/bborbe/errors to v1.7.5, github.com/bborbe/kafka to v1.31.1, github.com/bborbe/log to v1.7.13, github.com/bborbe/notification to v0.7.15, github.com/bborbe/vault to v0.13.1, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.25.1

- refactor: switch vault library imports from github.com/bborbe/vault-cli/pkg/... to github.com/bborbe/vault/pkg/... (domain, ops, storage)

## v0.25.0

- docs: use `$HOME` paths in the README vault example
- feat: expand `$HOME/` and `${HOME}/` in vault paths beside `~/`

## v0.24.4

- chore: update go module dependencies

## v0.24.3

- chore: update Go to 1.27.5 and github.com/bborbe/cqrs to v0.6.19, github.com/bborbe/errors to v1.7.2, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/log to v1.7.11, github.com/bborbe/notification to v0.7.14, github.com/bborbe/time to v1.27.31, github.com/bborbe/vault-cli to v0.208.0, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.24.2

- chore: update go module dependencies

## v0.24.1

- chore: remove 23 stale vulnerability ignore IDs from `Makefile` and `.trivyignore` (withdrawn advisory, module absent from `go.mod`, or version outside the affected range)

## v0.24.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install a pinned, checksum-verified Trivy release so `test` stops failing on the retired keyring helper

## v0.23.12

- chore: update Go to 1.27.4

## v0.23.11

- chore: update github.com/bborbe/kafka to v1.29.13, github.com/bborbe/log to v1.7.8, github.com/bborbe/notification to v0.7.11, github.com/bborbe/time to v1.27.27, github.com/bborbe/vault-cli to v0.192.0, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.23.10

- chore: restate the do-not-merge contract in the gate workflow

## v0.23.9

- chore: update github.com/bborbe/cqrs to v0.6.15, github.com/bborbe/errors to v1.6.6, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/log to v1.7.6, github.com/bborbe/notification to v0.7.10, github.com/bborbe/time to v1.27.25, github.com/bborbe/vault-cli to v0.185.1

## v0.23.8

- chore: update github.com/bborbe/cqrs to v0.6.14, github.com/bborbe/errors to v1.6.5, github.com/bborbe/kafka to v1.29.1, github.com/bborbe/notification to v0.7.6

## v0.23.7

- chore: update github.com/bborbe/cqrs to v0.6.13, github.com/bborbe/errors to v1.6.4, github.com/bborbe/kafka to v1.29.0, github.com/bborbe/notification to v0.7.4, github.com/bborbe/vault-cli to v0.183.0

## v0.23.6

- chore: update Go to 1.27.3 and github.com/bborbe/kafka to v1.28.5, github.com/bborbe/log to v1.7.5, github.com/bborbe/notification to v0.7.3, github.com/bborbe/time to v1.27.18, github.com/bborbe/vault-cli to v0.177.0

## v0.23.5

- chore: update github.com/bborbe/vault-cli to v0.169.1

## v0.23.4

- chore: update github.com/bborbe/vault-cli to v0.168.7

## v0.23.3

- chore: update go module dependencies

## v0.23.2

- chore: update Go to 1.27.2 and github.com/bborbe/cqrs to v0.6.12, github.com/bborbe/errors to v1.6.3, github.com/bborbe/kafka to v1.27.1, github.com/bborbe/log to v1.7.4, github.com/bborbe/notification to v0.7.2, github.com/bborbe/time to v1.27.16, github.com/bborbe/vault-cli to v0.168.4, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0

## v0.23.1

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.23.0

- feat: Remove the repo's own notification channel — `pkg/notify` (Telegram client, OpenClaw webhook client, log sender), the per-type sender selection, `factory.CreateNotifiers` and the generated notifier mock are gone; watcher entries stay filter-only and every matched event is published into the shared notification core. The retirement ordering rule and the operator waiver of it are recorded in `docs/ordering-live-channel-retirement.md`

## v0.22.0

- feat: Publish matched task events into the shared notification core as `agent-escalation` commands with a nil target, sent through the CQRS Kafka command sender from `pkg/publish`; the message names the task, status, phase and assignee and links back to the note, the four source fields ride along as metadata, and duplicate suppression is one per-watcher window keyed on task+phase, measured on an injectable clock and consumed by the attempt itself

## v0.21.0

- feat: Make watcher entries filter-only and move the publish destination to the `KAFKA_BROKERS`/`TOPIC_PREFIX` environment variables, with fail-fast startup naming the missing variable and the effective topic prefix logged at INFO; a config still carrying `type`/`url`/`token`/`chat_id` now refuses to load

## v0.20.6

- chore: update Go to 1.27.1 and github.com/bborbe/errors to v1.6.1, github.com/bborbe/time to v1.27.14, github.com/bborbe/vault-cli to v0.126.3

## v0.20.5

- chore: update github.com/bborbe/time to v1.27.12, github.com/bborbe/vault-cli to v0.121.3, github.com/onsi/gomega to v1.43.0

## v0.20.4

- chore: update github.com/bborbe/vault-cli to v0.121.0

## v0.20.3

- chore: update github.com/bborbe/vault-cli to v0.118.6

## v0.20.2

- chore: update github.com/bborbe/vault-cli to v0.118.5

## v0.20.1

- chore: update github.com/bborbe/errors to v1.6.0, github.com/bborbe/time to v1.27.11, github.com/bborbe/vault-cli to v0.118.4

## v0.20.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v0.19.7

- exclude no-fix docker/containerd advisories in checker config (GO-2026-4883/4887/5064/5338/5622/5932 v1 no-fix)
- chore: update Go to 1.27.0 and github.com/bborbe/errors to v1.5.20, github.com/bborbe/time to v1.27.10, github.com/bborbe/vault-cli to v0.114.6, github.com/onsi/ginkgo/v2 to v2.32.1

## v0.19.6

- chore: Run `gofmt -w` last in the `format` target so golines wrapping is normalized before the gofmt lint check passes
- chore: Bump golangci-lint to v2.13.1 and errcheck to v1.20.0 for Go 1.27.0 toolchain compatibility

## v0.19.5

- update Go to 1.26.6 and update dependencies, fixing GO-2026-5026, GO-2026-5972, GO-2026-6090, GO-2026-6218

## v0.19.4

- fix: stamp AND expire notification dedup entries with the injectable libtime clock (both sides, not just the write)
- test: add a fake-clock regression spec proving TTL expiry without sleeping

## v0.19.3

- chore: Delete tools.go — tool CLIs no longer declared as module dependencies; pinned via tools.env and `go run pkg@$(VERSION)` in Makefile
- chore: Remove all `replace`/`exclude` directives and tool-only requires from go.mod; keep only application deps
- chore: Bump all `github.com/bborbe/*` deps to latest
- chore: Bump `golang.org/x/*` transitive deps to latest

## v0.19.2

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v0.19.1

- fix(help): correct misleading $XDG_CONFIG_HOME wording to the real ~/.config/task-watcher/config.yaml path in --help and README; add config location to command Long help

## v0.19.0

- feat: Add XDG config directory support ($XDG_CONFIG_HOME/task-watcher/) with legacy ~/.task-watcher/ fallback
- update go 1.26.1 → 1.26.5
- update vault-cli v0.48.6 → v0.96.6 (adapt watcher.go to new WatchDir/Task accessor API)
- update bborbe/* deps (errors, collection, math, parse, run, time, validation)
- update golangci-lint v2.11.3 → v2.12.2, osv-scanner v2.3.4 → v2.4.0
- update golang.org/x/sys, term, google genproto and misc indirect deps

## v0.18.1

- Update Go dependencies across the board
- Fix flaky config test to not assert error on missing local file
- Add --allow-parallel-runners to golangci-lint

## v0.18.0

- feat: Fan out vault events to all configured watchers with per-watcher filter and dedup
- refactor: Remove --dry-run flag (use log action type in config instead)

## v0.17.0

- feat: add Telegram Bot API notifier (`pkg/notify/telegram.go`) with TTL-based dedup and token-safe logging
- feat: add log notifier (`pkg/notify/log.go`) replacing dry-run mode for debug/dry-run observation
- refactor: delete `pkg/notify/dry_run.go` and `pkg/notify/dry_run_test.go`, replace factory references with `NewLogNotifier`

## v0.16.0

- feat: Replace flat config with watchers list supporting multiple independent notifiers per process

## v0.15.0

- feat: replace permanent dedup with TTL-based dedup — webhooks re-fire after configurable `dedup_ttl` (default 5 minutes) so missed notifications are retried

## v0.14.2

- refactor: migrate OpenClaw notifier from /hooks/agent to /hooks/wake endpoint with simplified payload shape (text + mode)

## v0.14.1

- fix: remove exclude directives from go.mod so `go install @latest` works

## v0.14.0

- feat: log version field on startup so operators can confirm which build is running

## v0.13.0

- feat: add slog logging to real notifiers — debug log before HTTP call (method, url, headers, masked auth), info log after successful delivery, debug log on dedup skip

## v0.12.2

- fix: tests no longer hang when ~/.task-watcher/config.yaml exists on host
- docs: add install and replace/exclude rules to DoD

## v0.12.1

- docs: update README with webhook formats section, link to OpenClaw webhook spec, trim phases to actionable set

## v0.12.0

- feat: replace single `vault.path` config with `vaults` map supporting multiple Obsidian vaults, each with its own `path` and `tasks_dir`, watched simultaneously by one process

## v0.11.0

- feat: add OpenClaw webhook format support with `format: openclaw` config field, `webhook_token` auth header, and OpenClaw-shaped payload `{name, message, wakeMode, deliver}` sent to `/hooks/agent`

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## v0.10.1

- fix: dry-run notifier now logs JSON body and Content-Type header to show the full HTTP request that would be sent

## v0.10.0

- feat: add --dry-run flag that replaces HTTP webhook notifier with a logging-only notifier for safe testing

## v0.9.0

- feat: add default config path ~/.task-watcher/config.yaml so --config flag is optional

## v0.8.0

- feat: add --version flag to CLI using cobra's built-in version support with ldflags injection

## v0.7.0

- feat: replace stdlib flag with cobra in pkg/cli, eliminating glog flag pollution from --help output

## v0.6.0

- feat: implement main.go with flag parsing, config loading, signal handling, and graceful shutdown

## v0.5.0

- feat: add pkg/factory with pure composition factory functions CreateConfigLoader, CreateNotifier, and CreateWatcher

## v0.4.1

- refactor: consolidate counterfeiter mocks to project-root mocks/ directory, matching vault-cli convention

## v0.4.0

- feat: add pkg/watcher with vault file-watching, task frontmatter filtering by assignee/status/phase, and notifier integration

## v0.3.0

- feat: add pkg/notify with HTTP webhook notifier, in-memory deduplication, and Counterfeiter mock

## v0.2.0

- feat: add pkg/config with YAML config loader, field validation, and ~/  expansion

## v0.1.1

- chore: remove skeleton-specific code (Kafka, BoltDB, Sentry, HTTP handlers, build-info-metrics) and replace main.go with minimal placeholder

## v0.1.0

### Fixed
- Exclude golangci-lint v1 transitive dep, update kafka to v1.22.8
- fix: pin opencontainers/runtime-spec to v1.2.1 to resolve containerd v1.7.30 compilation failure with Go 1.26

### Added
- Initial project structure from go-skeleton
- Module github.com/bborbe/task-watcher
