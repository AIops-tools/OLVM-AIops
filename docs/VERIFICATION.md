# olvm-aiops — Verification

What is guaranteed by tests, what was verified against a live engine, and what is still open.

## 1. Test suite (no engine needed)

`uv run pytest` — the platform tests load **payloads captured from a live engine**
(`tests/fixtures/`), not hand-written dicts:

| Fixture set | Engine state |
|---|---|
| `olvm-4.5.5-installing` | Fresh install: host `installing`, data center `uninitialized`, image repository `unattached`, empty VM collection (`{}`) |
| `olvm-4.5.5-host-rebooting` | Host `reboot` during the engine's 600 s post-deploy wait, jobs `started`, alert 9000 |
| `olvm-4.5.5-running` | Host and data center `up`, NFS data domain attached, a VM, disks, networks, statistics, a 404 fault, a start action traced to `up`, a 409 "disks are locked" refusal |

SSO session ids printed in login events are redacted in every fixture.

## 2. Live verification — done (2026-09-15)

Engine: **Oracle Linux Virtualization Manager 4.5.5-1.73.el9** on Oracle Linux 9.8, Keycloak
enabled (engine-setup default), one KVM host (OL 9.8, nested under another hypervisor), an NFS data domain
and one VM.

- [x] `doctor` logs in as `admin@ovirt@internalsso` and reports the product and version.
- [x] TLS: with the engine CA and an IP URL, verification fails and is reported as a TLS
      problem naming the FQDN / `ca_file` fixes, not as an unreachable engine.
- [x] SSO token: no `expires_in`; `exp` is Long.MAX as a string — renewal stays reactive on 401.
- [x] Every read: data centers, clusters, hosts, storage domains (data-center-scoped status),
      VMs, VM statistics, events (severity threshold, page, `after_index`, `since_minutes`), jobs
      (newest first) — through the real connection, no mocks.
- [x] `host_health_rca`: a host in `reboot` reported as in progress; alert 9000 as low.
- [x] `storage_capacity_rca`: the active NFS domain (86.5 % free) healthy; the unattached image
      repository skipped.
- [x] `vm_health_rca`: found a real defect in its first live run — an error event from a
      refused start kept a VM that started two minutes later flagged high. Fixed (superseded
      events are `info`) with a positive control.
- [x] Independent code review, each finding confirmed on the live engine before it was fixed:
      - event paging: with `max=limit+1`, page 2 started one row late — event 166 appeared on
        no page. The engine's page size is `max`. Fixed; a fake that pages exactly like the
        engine now walks every event once.
      - host attribution: the storage-attach event carries `host`, `storage_domain`,
        `data_center` and `cluster` refs; it is about the domain, not the host that ran it.
      - a down, non-HA VM stayed unhealthy indefinitely because of a failed start from before
        its last run. Fixed: a later start supersedes, and events have a window (24 h).
- [x] Second review (four independent reviewers: security, engine semantics, gaps, docs and
      tests). Each high finding was reproduced on the live engine before it was fixed:
      - **CLI calls were not audited.** `olvm-aiops host list` returned the host and never
        created `audit.db`; the same call over MCP wrote a row. Every CLI read now calls the MCP
        tool of the same name. Re-verified live: one audit row per command. A test fails if a CLI
        module imports the ops layer, and one checks that every read tool has an audited command.
      - **The CLI never revoked its SSO token.** A traced CLI run sent the login and the read and
        exited without a logout. Re-verified live: `POST /ovirt-engine/services/sso-logout` → 200
        at exit.
      - **The `after_index` cursor skipped events.** Cursor 153 returned 173..169; 154..168 were
        never returned. The cursor now reads oldest first (re-verified: cursor 172 → 173..176).
      - **A connect timeout was reported as a slow engine.** A black-holed address produced "the
        engine accepted the connection … raise timeout". It now says the engine is unreachable.
      - **Engine-wide alerts reached no diagnosis** (certificate expiry, no engine backup, HA
        reservation — codes from ovirt-engine's own `AuditLogType`): new `engine_health_rca`. Its
        first live run found one more false alarm: event 986 "Data Center is being initialized"
        (its `host` ref is `{"name": "Unavailable"}` with no id) stayed medium with the data
        center up. Data-center status events are now superseded while the data center is up
        (re-verified live: `healthy: true`, 986 reported as `info`).
      - Fixed from code evidence, without a live reproduction: a wrong password retried as a fresh
        login on every tool call (3 calls → 3 logins, simulated); a recovered host or auto-resumed
        VM staying high for 24 h; `eventsTruncated` true on any busy engine; a master-password
        error returned to MCP clients as "operation failed" and to the CLI as a traceback; engine
        text with rich markup breaking CLI output; `http://` URLs sending the password in clear.

Every rule added after either review has a test that fails when the rule is removed, checked by
mutating each rule and re-running its tests (second review: 43 of 43 caught).

Engine behaviour recorded along the way. Each rule the tool derives from it is covered by a test;
the start-action trace, `follow=` and the `Correlation-Id` echo are recorded for future writes
and are not exercised by a test:

| Behaviour | Consequence in the tool |
|---|---|
| Counts/sizes/flags are strings, times are epoch-ms numbers | `as_int` / `as_bool` / `ms_to_iso` everywhere |
| Attached storage domains have no status in `/storagedomains` | status joined from `/datacenters/{id}/storagedomains` |
| `/jobs` + any `search` → HTTP 400; jobs come oldest first | no search; sort newest first locally |
| Events `time > "<date>"` returns all or nothing by format; `from=<index>` is exact | `after_index` + client-side `since_minutes` |
| `follow=` on `/clusters` → HTTP 500 | not used |
| Event pages are sized by `max`; `page N` with one extra row shifts every page | page N uses `max=limit`; next page probed |
| Storage and VM events carry the host that executed them | not attributed to that host |
| Login events print the SSO session id | redacted (before truncation, so a cut cannot expose part of it) |
| `/ovirt-engine/services/health` needs no login and answers `DB Up!Welcome to Health Status!`; the API root carries `time` (epoch ms) | `engine_health_rca` (health check, clock skew) |
| `from=<index>` with `sortby time desc` returns the newest events above the cursor | the cursor reads `sortby time asc` |
| An event can carry a placeholder `host: {"name": "Unavailable"}` with no id | only refs with an id count |
| Event 986 stays in the log after the data center comes up; code 13 "Status of host … set to Up" marks a host's recovery | superseded rules |
| The host (vdsm) certificate lasts 5 years, the engine web certificate 398 days (lab: 2031-09-16 / 2027-10-18) | expiry comes from the engine's own certificate events, never a hard-coded lifetime |
| Start action: 200 `complete` in 0.23 s, VM `up` after 72.7 s; `Correlation-Id` echoed into events | no writes until each can confirm its outcome |
| Event 10802 wraps one vdsm command (`VDSM <host> command <Name>VDS failed: <message>`); a `logon` against a guest with no agent logs it with a `host` ref and **no `vm` key** | grouped per command, not per code; a guest-agent command whose message names the agent is diagnosed as a guest condition, with the host's VMs as candidates |

## 2b. Production validation by a user (2026-09-15, issue #1)

A user ran 0.1.0 against **a small production engine with 8 hosts, an FC data domain and a
self-hosted storage domain** — installation, `init`, `doctor` and the read-only MCP tools all
worked, and the results matched the engine's own API data. He reached the server over
Streamable HTTP through a wrapper of his own; this package ships **stdio only**, and that
wrapper is not part of what was verified.

Beyond the lab this covers **multi-host** (all 8 hosts evaluated) and an **FC** data domain.
It does not cover an engine without Keycloak, storage under pressure, or
scale past the scan limits (a read-only account has since been covered — §2c) — and everything else in §3 is still open.

He reported his run as observations, not as bugs ("the MCP behaved well in this environment").
Two of them were defects all the same, and both are fixed:

- **A guest problem reported as a host fault.** He saw event 10802
  (`VDS_BROKER_COMMAND_FAILURE`, "VDSM *host* command VmLogonVDS failed: Guest agent
  non-responsive") on two hosts that were `up`, `externalStatus: ok`, with no update or
  reinstall pending; he did not quote a severity. Reproducing the event here showed what the
  code did with it: `high`, under the generic "The engine logged a problem for this host" —
  an `error`-severity code that is in no catalogue falls through to that. The event wraps a
  single vdsm command and is logged against the host that ran it; a `VmLogon` / `VmLogoff`
  call is about a VM's guest agent. Now `low`, with the host explicitly not at fault, and
  never superseded by the host's own recovery.
- **The affected VM cannot be named from the event** — the engine sends no `vm` reference at
  all — and the user's judgement was that a single running VM on the host must stay an
  inference.
  Findings now carry `vmCandidates` (the VMs the engine reports on that host) as a candidate
  list, labelled as not confirmed in the tool description, the guardrails and the CLI.

The guest-agent defect was **reproduced and re-verified on the lab engine** (2026-09-16), not
only in tests: `POST /ovirt-engine/api/vms/{id}/logon` against a guest without a guest agent makes the
engine log exactly that event — `10802 error "VDSM olvm-kvm1 command VmLogonVDS failed: Guest
agent non-responsive"`, with a `host` ref and **no `vm` key at all**. Against the same engine
and the same event, the released 0.1.0 logic reported `1. [high] olvm-kvm1 … The engine logged
a problem for this host`; the fix reports `1. [low]`, names the guest agent, lists
`VM candidates (not confirmed): lab-vm1`, and leaves `healthy: true`. The host list is read
once and only when such a finding exists — the traced run of `host health` on an engine with
no guest-agent event sends no `/vms` request at all.

Reviewing that wording surfaced a gap of its own, fixed after the release: a domain whose
thresholds the engine reports as 0 produced **no space finding at any free space**. Verified
live by clearing `warning_low_space_indicator` on the lab domain — the diagnosis then reports
`low … no low-space warning set; only the critical blocker (5 GiB); free 86.5%` — and by
restoring it, which returns the domain to no findings. The unattached image repository, which
reports 0 for both thresholds, stays skipped.

One wording change from the same run: an FC domain at **192 % committed but 43.7 % used** was
correctly `low` and `healthy: true`, but the finding did not distinguish a planning limit from
current pressure. Its signal now carries actual use, and the cause says which of the two it is.

## 2c. Read-only account, by the same user (2026-09-17, issue #1)

The one item §3 called untested and the README recommends. He ran **0.3.0 against the same
production OLVM 4.5.5 engine under a separate account holding `ReadOnlyAdmin`**.

What the role covered, measured rather than assumed:

- `doctor` connected. `storage_domain_list` and `storage_capacity_rca` both read the
  **data-center-scoped** storage view — HTTP 200, the two attached FC domains with
  `statusSource: "dataCenter"` and a readable `active` status, `statusErrors` empty, neither
  scan truncated. That was the stated pass criterion, and its failure mode was stated with it:
  a domain coming back fine with an empty `statusErrors` under a role that cannot read the
  data center would have been the bug, not the pass.
- The unattached image repository was skipped by the capacity diagnosis, as designed.
- `host_health_rca`, `engine_health_rca` and `vm_health_rca` completed: **8 hosts, 23 VMs**,
  no truncated scans and no permission errors. Their `healthy: false` came from engine events,
  not from failed reads.

Cross-checked against the Administration Portal on the hosted-storage domain: the Portal shows
199 GiB total, 382 GiB allocated, 87 GiB used, 112 GiB available; the diagnosis reports
**192 % committed, 43.7 % used, 56.3 % free**, `low`, `healthy: true`. 382/199, 87/199 and
112/199 are exactly those three percentages.

**Not covered by this run**, and still open: both attached domains carry a 10 % low-space
warning, so the 0.3.0 behaviour for an *attached* domain with no warning threshold was not
exercised here (it is verified on the lab engine only, §2b).

Two defects came out of what he reported, both fixed:

- **A vdsm wrapper failure blamed on the host.** The Portal showed an `UpdateVmInterfaceVDS`
  failure ("cannot modify MTU") on a host and a failed `nic1` update on a VM at the same
  second. `host_health_rca` ranked the wrapper `high` under the same catch-all that produced
  the original 0.2.0 report — fixing the guest-agent condition had left every other vdsm
  command in it. The cause now names the command; the severity is **not** changed, because
  "cannot modify MTU" can genuinely be the host's own network. The two halves of the incident
  are now linked by `relatedVmEvents` (candidates, paired on time and host), which is the
  correlation the Portal makes and neither diagnosis could.
- **A failed login reported as engine ill-health.** He noted two failed logins while setting
  the test account up. Measured against the fake engine: `USER_VDC_LOGIN_FAILED` (114, ERROR,
  in no catalogue) produced `[high] engine … The engine logged a problem for this engine` and
  `healthy: false` — so any engine where someone mistypes a password calls itself unhealthy
  for 24 hours. Now `low`, with the repeat count in the signal and no invented count
  threshold; `USER_ACCOUNT_DISABLED_OR_LOCKED` (160) gets its own `high` cause so the
  consequential outcome is still reported as one.

### 0.4.0 on the same engine, same account (2026-09-17/18)

- **`relatedVmEvents` validated live**: the `UpdateVmInterfaceVDS` 10802 finding was paired with
  the VM-side 935 vNIC update failure — `secondsApart: 0`, `returned: 1`, `truncated: false`,
  presented as a candidate. This was the one part of 0.4.0 that existed only in tests.
- Event 114 reported `low` with the authentication cause (the failed logins were intentional).
- Still unexercised: a host showing both a `VmLogonVDS` transport timeout and a guest-agent
  failure (has not occurred there).

Two more catch-all instances came out of his raw rows, both fixed in 0.4.1:

- `DeleteImageGroupVDS failed: Image does not exist` is **10803**, the host-less storage-pool
  sibling of 10802 — not 10802, which I had told him it was. It fell into the engine
  diagnosis's catch-all.
- The manual `unlock_entity.sh` record is **2024 at `alert`**. I had told him it was `normal`
  and therefore invisible, from the enum declaration; the script inserts its own row at
  severity 10 and never touches the enum. His team's fix of a real lock was reported as a high
  engine problem. The row carries no structured reference (the INSERT sets none), so it cannot
  be tied to an entity except by text — and it preceded the image failure, so it supersedes
  nothing.

### 0.4.1 on the same engine, same account, 96-hour window (2026-09-19)

The reporter ran 0.4.1 against the production rows that motivated it:

- **10803** stays `high` and names `DeleteImageGroupVDS` as its subject; the cause says it comes
  from the storage-pool broker and is not a fault of the engine itself.
- **2024** (manual `unlock_entity.sh`) is `low`, describes the database repair, asks for the
  entity to be checked for consistency, and supersedes nothing.
- `healthy: false` now rests on the later image-not-found failure, not on the repair — which his
  team is investigating as a separate storage incident.
- **114** stays `low` (all six failed logins in the window were intentional).
- 25 events evaluated, not truncated; health servlet HTTP 200.

Still not exercised in production: the 0.3.0 behaviour for an attached domain with no
low-space warning threshold, and a host showing both a `VmLogonVDS` transport timeout and a
guest-agent failure.

## 3. Live checklist — still open

- [ ] An engine **without** Keycloak (`admin@internal`).
- [x] A **read-only** account (`ReadOnlyAdmin`) — done on a production engine (§2c): every
      read and all four diagnoses worked and the data-center storage views were readable.
      Open under that role: nothing exercised a data center the role *cannot* read, so the
      `statusErrors` path itself is still only covered by tests.
- [ ] **Multi-host** cluster — partly done: 8 hosts evaluated on a production engine (§2b).
      Open: SPM on one host and one host `non_responsive` (stop vdsmd) — the finding must
      carry `status_detail`.
- [ ] **Storage faults**: fill a domain below `warning_low_space_indicator` and below
      `critical_space_action_blocker` (the engine must refuse a new disk — confirm the critical
      finding matches that refusal); put a domain in maintenance; block the NFS server so the
      domain goes `inactive`.
- [ ] **Paused VM**: exhaust a thin domain so a guest pauses on I/O error; `vm_health_rca` must
      rank it high and point at storage.
- [ ] **Scale**: more than 1000 VMs or events — the truncation and scan flags must turn true.
- [ ] Storage back-ends and deployments — partly done: an **FC** data domain read correctly,
      with a self-hosted storage domain in the same engine (§2b). Open: iSCSI and Gluster
      domains, a self-hosted **engine** deployment as such, and OLVM on Oracle Linux 8.
- [ ] An engine behind a directory profile (LDAP / AD user@profile).
- [ ] An engine serving a **translated** `AuditLogMessages` bundle: the guest-agent
      rule reads the command name and the message out of the engine's English text, so
      on a localized engine event 10802 falls back to a plain host finding (an
      over-report, never an under-report). Not reproduced.
- [ ] An engine that has run for days: host and VM events on both sides of the 24 h window
      (`eventsOutsideWindow`), and a VM that failed, started and was shut down again.
- [ ] Login backoff: change the account password while the MCP server runs — one failed
      login per 60 s, not one per call (only simulated so far).
- [ ] Certificate and backup alerts on an engine that raises them (845–849, 876–883, 9022,
      9023): `engine_health_rca` / `host_health_rca` must report them with their own cause.
- [ ] A recovered host (stop and start vdsmd) and an auto-resumed paused VM: their old events
      must be superseded.

## 4. Writes (not in this release)

Before any write tool ships, verify on a live engine for that action: the action response, the
object's state transitions until its target state, the job's final status, and that a
`Correlation-Id` request header ties the resulting events to the call — and that the audit row
and any undo token reflect the confirmed outcome, not the engine's immediate `complete`.

## Governance hardening — local synthetic verification (2026-10-30)

The shared governance tests exercise a durable `pending` row before a write, refusal when the audit DB cannot persist that row, a visible pending row after finalization failure, explicit reconciliation to `unknown`, async/preview parity, result minimization, and metadata-only telemetry with `AIOPS_WORKFLOW_ID`. The tests use a temporary SQLite DB and synthetic tools; they do not claim a new live upstream write was performed. Existing audit rows and rotated archives from earlier releases are not automatically scrubbed. A pending intent from another process is never auto-reconciled. On POSIX the rotation/intent lock spans processes; on Windows it currently protects only threads in this process.

## VM pagination — issue #2 (2026-11-02)

The [oVirt Engine API model, §3.7.5](https://ovirt.github.io/ovirt-engine-api-model/4.4/index#pagination)
defines `search=page N` with `max` as the page size and warns that the API is
stateless: concurrent changes can duplicate or omit objects between pages.
The [VM list method](https://github.com/oVirt/ovirt-engine-api-model/blob/master/src/main/java/services/VmsService.java)
guarantees ordering only when `sortby` is present. `vm_list` therefore adds a
default `sortby name asc`, uses the same `max` on every page, and probes the next
page before reporting `truncated` / `nextPage`. A fake that implements these
server semantics verifies that five VMs cross three pages without a shifted
boundary. A local HTTP server test also exercises SSO login, real httpx query
encoding and the same page walk through `OlvmConnection`. The CLI and MCP inputs
both expose `page`.

**Live feedback, 2026-11-03:** [the issue reporter](https://github.com/AIops-tools/OLVM-AIops/issues/2#issuecomment-6592780162)
walked both OLVM 4.5.5 targets with `sortby name asc`, `limit=20`: manager02
returned 61 unique VMs across four pages, no duplicates, 600 configured vCPUs,
and a final null `nextPage`; manager03 returned one VM and four vCPUs. No VM
was missing `vcpus`. The same engines returned HTTP 200 and zero VMs for our
generated `sortby name page 1`; the new regression fake reproduces that observed
response before testing the explicit `asc` fix. The reporter also observed
`limit=1000` clipped by the MCP client before the model saw all rows and the
pagination metadata; the model then calculated from the visible subset. Skill
guidance now uses 20-row pages and forbids totals from clipped results.

**Reporter live verification, 2026-11-05 (Asia/Shanghai):**
[issue #2 follow-up](https://github.com/AIops-tools/OLVM-AIops/issues/2#issuecomment-6636609189)
confirms `vm_capacity_summary` on installed **0.7.2** against production
**OLVM 4.5.5**. Complete scans on two targets returned `complete=true`,
`incompleteReason=null`, and capacity fields matching internally validated
inventories. A later query reflected an inventory change. A deliberately small
page size with `max_pages=1` returned `complete=false`,
`incompleteReason="page_limit"`, null definitive totals and populated observed
partial totals. The reporter also confirmed that specialist-skill guidance
resolved presentation-layer misinterpretation; this is user-reported evidence,
not a new maintainer-run live test. The follow-up does not separately confirm
`vm_list` without an explicit search.

Unit fakes and a real HTTP client
against a local engine stub verify complete pages, missing CPU values, duplicate
VM IDs, a page cap, host topology and compact output. `complete` means the page
walk finished and every required metric was available; it does not mean a
single consistent snapshot. Concurrent create/delete activity and an inventory
larger than 1000 VMs remain unverified.

## Default VM query confirmed — 2026-12-10

[Reporter confirmation](https://github.com/AIops-tools/OLVM-AIops/issues/2#issuecomment-7553088590)
records December 4 tests of installed 0.7.3 on production OLVM 4.5.5.
vm_list(limit=20), without search, returned 20 VMs, page=1, nextPage=2,
truncated=true and total=null. Page 2 returned another 20 with nextPage=3,
all IDs present and no overlap. The staged check and deployed default read
passed. This is a bounded two-page check, not a full inventory scan or a
concurrent-change consistency test. The original default-query defect is
confirmed resolved within that scope.


## MCP execution outcome consistency — 2026-12-27

The shared adapter now executes the SDK tool callable once without result
conversion, waits for the original governed value to complete audit/undo,
then uses SDK metadata conversion and projects explicit execution errors or
outcomeUnknown into isError=true. Ordinary business lists or strings are not
classified by searching their content. Legacy list/text failures have internal
carriers; JSON shapes are retained. Unknown list failures add outcomeUnknown
and the existing verify-before-retry note to their error item. Audit keeps
summary-only error/unknown metadata and does not record false failure undo.
This corrects implementation of the existing outcome contract; no authorization
switch, approval gate, audit bypass or automatic retry was introduced.

The new test_mcp_execution_outcomes.py regressions fail against this repository's
pre-fix HEAD. They cover explicit unknown without an error field, null and
nested item-error successes, raw value compatibility and real stdio sessions.
A synthetic mutation checks durable pending intent before its one execution,
final audit status and no undo on failure. Synthetic failures use this tool's
own existing exception classification; no production requests or faults are
involved. Read-only previews have no uncertain-exception handler and skip that
specific case while still testing explicit unknown result projection. These
are local protocol tests, not newly claimed live platform acceptance.

Release validation for 0.7.4: 530 passed in 175.02s (0:02:55). Ruff, Bandit (zero Medium+)
and all five root gates passed. Fresh outside-checkout wheel installation with
site-packages imports and the resolved MCP SDK passed the outcome suite;
additional declared-return-schema regressions passed in source and installed
environments. This is local protocol evidence, not new live platform testing.


## CLI input and current documentation — 2026-12-29

The new `test_cli_secure_inputs.py` contract covers encrypted stdin storage,
hidden-prompt compatibility, legacy argv warnings on stderr, whitespace and
line-ending handling, bounded reads, and failure before password resolution
or storage for invalid inputs. These use synthetic credentials and isolated
stores; they add no live platform acceptance or production fault evidence.
The original credential path failed the new regressions before the correction.

Current installation examples and capability claims were reviewed separately
from historical verification records. Vendored governance source, platform
operations, authorization, risk levels, budgets and undo design are unchanged.
Full release validation and actual channel acceptance are recorded separately.

Release-candidate validation after the 0.7.5 bump: the locked full
suite passed (574 collected cases), Ruff passed, and Bandit reported zero
Medium-or-higher findings. A fresh outside-checkout installation of the built
wheel matched all Python source hashes and passed the MCP outcome tests.
All 35 tool suites and all five handbook gates passed for this batch.
