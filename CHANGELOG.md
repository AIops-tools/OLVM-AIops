# Changelog

## v0.7.4 — 2026-12-27

- Fixed execution failures and unknown outcomes being returned with a successful MCP envelope. Governance completes on the original result before one SDK conversion; the operation executes once.
- Explicit legacy list/text failure carriers preserve JSON shapes while recording truthful error/unknown audit summaries and avoiding false undo records. Ordinary business lists, nested item errors and literal text remain successful.
- Added direct and actual stdio regressions for outcome flags, audit results, a single durable intent, one execution, success boundaries and raw value compatibility. Authorization, durable-intent enforcement, budgets and undo policy are unchanged.

## v0.7.5 — 2026-12-29

- Add bounded `secret set --stdin` input, retain hidden prompts and legacy `--value` compatibility, and warn about command-line exposure on stderr. Reject invalid or conflicting stdin before unlocking the credential store.
- Default current setup examples to TLS certificate verification and clarify encrypted-store scope and legacy plaintext cleanup.
- Clarify current audit persistence boundaries and retain historical verification evidence.

- Add layered PR/push CI, weekly full/compatibility runs, and full release checks with verified wheel artifacts.

- Recorded December 4/9 user validation with explicit environment and scope limits.

## v0.7.3 — 2026-12-02

- Updated verification records with the reporter's production OLVM 4.5.5 checks of complete and page-limited capacity summaries on 0.7.2 (issue #2).

- Clarified the searchable display name to identify the supported products. Install IDs and API behavior are unchanged.

## v0.7.2 — 2026-11-03

### Fixed
- Default `vm_list` searches now use `sortby name asc`. Two live OLVM 4.5.5 engines returned HTTP 200 with zero VMs for `sortby name` without a direction. Caller-supplied bare `sortby` clauses also gain `asc`.
- Agent guidance now uses 20-row VM pages and rejects fleet totals from a clipped MCP response.

### Added
- `vm_capacity_summary` / `olvm-aiops vm capacity` aggregates VM count, configured vCPUs, physical host cores and assignment ratio inside the server, without sending VM rows to the model. It marks incomplete scans and unavailable metrics explicitly; stateless pages never promise an atomic snapshot.

## v0.7.1 — 2026-11-02

### Fixed
- `vm_list` now exposes one-based `page` and `nextPage` in MCP and CLI. It uses the engine's `page N` search clause with a constant page size and ordered results, so callers can reach VMs beyond the first batch without shifting page boundaries. `total` is `null` because the engine does not return an atomic collection count; concurrent inventory changes can still make a multi-page traversal inconsistent.

## v0.7.0 — 2026-10-30

### Security and observability (BREAKING)
- **BREAKING:** Writes now require a durable audit intent before contacting the upstream platform. If the audit database cannot accept the intent, the write fails closed; a failed final audit update leaves an unresolved `pending` intent.
- Real writes now commit a durable `pending` audit intent before the upstream call. If audit storage is unavailable, the write does not start; a failed final update leaves a visible pending intent and blocks further writes in that process.
- Audit rows retain outcome metadata instead of full business responses. `AIOPS_WORKFLOW_ID` links calls across a workflow; optional `AIOPS_TELEMETRY=1` emits metadata-only JSON events and `AuditEngine.health()` reports audit failures and pending intents.


## v0.6.0 — 2026-10-15

### Fixed
- The MCP server moved from a top-level `mcp_server` package to
  `olvm_aiops.mcp_server`. Every AIops tool used to ship its own top-level
  `mcp_server`, so installing two of them into one environment merged the two
  into one package: `olvm-aiops-mcp` could start another tool's server, and
  `olvm-aiops undo` wrote audit and undo rows into the other tool's home
  directory. Installs through `uvx`, the Claude Code plugin or the OpenClaw
  bundle were isolated and unaffected. The `olvm-aiops-mcp` command is
  unchanged; only code that imported `mcp_server` directly must now import
  `olvm_aiops.mcp_server`.

## v0.5.0 — 2026-10-15

### Added
- MCP tool annotations derived from each tool's governance `risk_level`, so
  clients can gate approval from `tools/list` alone. `low` tools advertise
  `readOnlyHint: true`; every other tool advertises `readOnlyHint: false` and
  `destructiveHint: true`. The `medium` tier includes deletes and hard
  power-offs, so a tool is never advertised as non-destructive on the strength
  of its tier. `idempotentHint` only repeats an explicit declaration. The exact
  level is published in `_meta` under `io.github.AIops-tools/riskLevel`. These
  are hints for the client; audit and undo are unchanged.

## v0.4.1 — 2026-09-19

The reporter's raw event rows ([#1](https://github.com/AIops-tools/OLVM-AIops/issues/1))
showed two more events falling through the catch-all that 0.4.0 fixed for 10802.

### Fixed
- Event 10803 (`IRS_BROKER_COMMAND_FAILURE`, "VDSM command ${CommandName} failed: ${message}")
  now names its command instead of reporting "The engine logged a problem for this engine".
  It is 10802's storage-pool sibling with no host in its template, so it lands in the engine
  diagnosis (live: `DeleteImageGroupVDS failed: Image does not exist in domain`). Its severity
  is unchanged. It is also grouped per command, so two different storage-pool failures are two
  findings rather than the newest one classifying both — the grouping 0.2.0 needed for 10802.
  The cause is corrected wherever the row's references send it.
- Event 2024 (`unlock_entity.sh` run by hand) is no longer a high engine problem. The enum
  declares no severity, but the script inserts its own audit row at severity 10 (`alert`),
  with a fixed message and no structured reference. So an operator's manual repair of a real
  lock was reported as a fault of the engine for 24 hours. It is now `low` with a cause that
  says what it is, and it is **not** used to supersede anything: the entity is named only in
  its text, and live the unlock *preceded* the image-not-found failure on the same id, which
  stays `high` on its own.

## v0.4.0 — 2026-09-17

A second production run of the same engine ([#1](https://github.com/AIops-tools/OLVM-AIops/issues/1)),
this one under a `ReadOnlyAdmin` account. The role covered every read and all four diagnoses;
two defects came out of what it reported.

### Added
- Every event-10802 finding carries `relatedVmEvents`: the VM-naming warning-or-worse events
  the engine logged within `windowSeconds` (60) on the same host, as `{events, returned, limit,
  truncated, windowSeconds}` with a signed `secondsApart` on each. The engine records a vdsm
  call's failure against the host and the operation's own failure against the VM as two
  separate events, so `host_health_rca` and `vm_health_rca` each held one half of the same
  incident with nothing linking them (live: an `UpdateVmInterfaceVDS` wrapper and a failed
  `nic1` update, the same second). They are paired on time and host only, and labelled as
  candidates in the tool description, the guardrails and the CLI — never as a mapping. An
  event naming a different host is excluded; one naming no host is kept. The list comes from
  the events already fetched, costs no extra read, and is returned even when empty.

### Fixed
- An event-10802 finding no longer says "The engine logged a problem for this host". The
  engine renders the event as "VDSM ${VdsName} command ${CommandName} failed: ${message}" —
  the command is the subject, and the host is where the call ran. Fixing only the guest-agent
  condition in 0.2.0 left every other command in that catch-all, which is how
  `UpdateVmInterfaceVDS failed: cannot modify MTU` — a rejected vNIC change — was reported as
  a fault of an otherwise healthy host. The cause now names the command. **The severity is
  unchanged**: "cannot modify MTU" may well be the host's own network, and only the
  guest-agent condition has a message that names the subject outright.
- A failed user login no longer makes the engine unhealthy. `USER_VDC_LOGIN_FAILED` (114) is
  `AuditLogSeverity.ERROR` and was in no catalogue, so the two failed logins from setting up a
  test account were ranked `high` with "The engine logged a problem for this engine" and
  `healthy: false` — on any engine where anyone mistypes a password, for 24 hours. It is now
  `low` and says what it is; the count stays in the signal and no count threshold is invented
  (how many is too many is the operator's policy, and the engine records none).
  `USER_ACCOUNT_DISABLED_OR_LOCKED` (160) gets its own `high` cause, so the consequential
  outcome — an account that can no longer log in at all, possibly this tool's own — is still
  reported as one.

## v0.3.0 — 2026-09-16

### Added
- `storage_capacity_rca` reports a domain the engine cannot warn about. The engine returns 0
  for a threshold that is not set, and 0 can never be crossed, so a domain with
  `warning_low_space_indicator: 0` produced no space finding at whatever free space — silence
  that reads as "nothing to report". It is now a `low` finding carrying the measured free
  space, in two forms: no threshold at all, or only the critical blocker (where the engine
  already refuses new disks, so there is no earlier signal). It does not invent a threshold of
  its own: how full is too full is the operator's policy and is not recorded on the domain.

### Fixed
- The over-commit severity is derived from the measured thresholds instead of from scanning
  the other findings' text — a finding that merely names the critical blocker (the new one
  does) was read as "the domain is low on space".

## v0.2.0 — 2026-09-16

First production feedback ([#1](https://github.com/AIops-tools/OLVM-AIops/issues/1)): a run
against a small production engine with 8 hosts and an FC data domain.

### Added
- `host_health_rca` findings for a failed guest-agent call carry `vmCandidates`: the VMs the
  engine reports on that host, as `{vms, returned, limit, truncated, total, scanTruncated,
  error}`. The event names no VM, so these are candidates to check — the tool description, the
  agent guardrails and the CLI ("VM candidates (not confirmed)") all say so. This adds one
  `/vms` read to the diagnosis, made once and only when such a finding exists; a VM list that
  cannot be read (a restricted account) is reported as `error` with `total: null`, never as a
  host running nothing, and does not fail the diagnosis. `scanTruncated` says the VM scan
  itself was cut at 1000, which makes `total` a lower bound. When the read failed there is no
  scan to describe, so `truncated` and `scanTruncated` are `null` rather than `false`. The
  envelope's `limit` is fixed; for the whole list on a busy host, read `vm_list` with
  `search="host=<name>"`.
- The over-commit finding's signal carries actual use next to the commitment
  (`committed 192.0% of capacity, in use 43.7% (56.3% free)`).

### Fixed
- A failed guest-agent call is no longer reported as a host fault. Event 10802
  (`VDS_BROKER_COMMAND_FAILURE`) wraps one vdsm command, and the engine logs it against the
  host that ran the call: `VmLogonVDS failed: Guest agent non-responsive` was ranked `high`
  under the generic "The engine logged a problem for this host" while the host was `up`,
  `externalStatus: ok`, with nothing pending. A `VmLogon` / `VmLogoff` command whose message
  names the guest agent is now `low`, says the host itself is not at fault, and is not
  superseded by the host's own recovery. The same command failing for another reason (a vdsm
  transport timeout, say) is about the host's link to vdsm and stays a host finding, as does
  every other vdsm command failure.
- Event 10802 is now grouped per condition — the command, plus whether the message names the
  guest agent — instead of per code. It wraps every vdsm command, so one group per host and
  code let the newest member classify the rest: a `SpmStatusVDS` failure followed by a
  guest-agent one was reported as the guest-agent finding, and its text appeared nowhere in
  the payload. The command alone is not enough either, because one command reports both
  conditions: a `VmLogonVDS` transport timeout must not be collapsed into a newer
  `VmLogonVDS` guest-agent failure.
- The over-commit cause no longer claims free space is "within the domain's own thresholds"
  when the engine set none. It reports 0 for a domain with no low-space warning, and 0 can
  never be crossed; the finding now says no check was made and points at the free space in
  its own signal.
- The over-commit finding now says which of two things it is: a planning limit while free
  space holds, or — together with a low-space finding — a promise that cannot be kept.
- The low-space action quoted a threshold the engine had not reported as `None GiB`.

## v0.1.0 — 2026-09-15

First release of olvm-aiops: governed operations for Oracle Linux Virtualization
Manager (OLVM) and upstream oVirt 4.5 engines, built from the AIops-tools line
template (vendored governance harness, encrypted secret store, CLI + MCP server).

### Added
- Engine connection over the REST API without the official SDK (which needs
  `pycurl` built from source): SSO password-grant login with the mandatory
  `ovirt-app-api` scope, `Version: 4` requests, the engine's own fault reason and
  detail in every error, one re-login and retry on 401 (the engine issues no
  refresh token), renewal serialised across threads, and timeouts reported as
  timeouts rather than connectivity faults.
- Targets carry the username with its profile (`admin@internal`, or
  `admin@ovirt@internalsso` on engines where setup enabled Keycloak — the default
  since 4.5.1), optional `ca_file` for the engine CA, and a per-target `timeout`.
- `olvm-aiops init` wizard and `olvm-aiops doctor` (login + engine product
  version); passwords stored encrypted.
- A 2xx response that is not JSON (a proxy error or SSO login page) is an error,
  not an empty collection, and so is an empty GET body; after a refused login —
  first or renewal — the target fails fast for 60 s so a changed password cannot
  lock the account; concurrent first calls share one engine session.
- Only `https://` engine URLs are accepted (login sends the password in the
  body); a connect timeout is reported as an unreachable engine, not a slow one;
  a wrong master password reaches MCP clients and the CLI as its own message.
- Every CLI read calls the MCP tool of the same name, so it is audited, budgeted
  and exits non-zero on failure; the CLI revokes its SSO token when it exits.
- Reads: data centers, clusters, hosts, storage domains (status joined from each
  data center), VMs and statistics, events (severity threshold, `page`,
  `after_index` cursor returning the events after it oldest first,
  `since_minutes`) and jobs (newest first), each listing with measured truncation.
- Diagnoses `engine_health_rca`, `host_health_rca`, `storage_capacity_rca` and
  `vm_health_rca`: findings ranked worst first with signal, cause and action.
  Every warning-or-worse event in the last `events_window_hours` (default 24)
  belongs to exactly one of them, one finding per subject and code; certificate,
  engine-backup, HA-reservation, storage-deactivation and time-drift events carry
  their own cause; a host set to Up, a VM started or reported back up, and a data
  center that is up again supersede their earlier events; `eventsTruncated` means
  the window itself was cut; over-commit alone is low.
