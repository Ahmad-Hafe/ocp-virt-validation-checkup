# TEST_SUITES Filtering Redesign

| | |
|---|---|
| **Author** | Ahmad Hafe |
| **Status** | Proposal — awaiting PM / UI alignment |
| **Bug** | [CNV-100623](https://redhat.atlassian.net/browse/CNV-100623) |
| **Feature PR** | [#116](https://github.com/openshift-cnv/ocp-virt-validation-checkup/pull/116) (tier-first implementation; see gap below) |
| **Audience** | PM, Console UI, CNV QE / checkup maintainers |

---

## Decision requested

Adopt **SIG-first** as the partner-facing model:

> Selecting a domain runs that domain’s full self-validation coverage.  
> Accepting the Windows EULA adds Windows on top.

| Partner chooses | Runs |
|-----------------|------|
| **Storage** | Tier-1 storage + Tier-2 storage |
| **Storage** + **Accept Windows EULA** | Tier-1 storage + Tier-2 storage + Windows |
| **Compute** / **Network** | Same pattern for that domain |

Tier-1 / Tier-2 remain internal (and available as advanced / API filters). They are **not** primary UI labels, and should **not** be branded as Basic / Complete.

![SIG-first: Storage + EULA → Tier-1 storage, Tier-2 storage, Windows](images/sig-first-test-suites-proposal.jpg)

---

## Problem

Partners select suites by domain. The backend does not match that mental model.

| Today | Partner expectation | Actual result |
|-------|---------------------|---------------|
| `TEST_SUITES=storage` | Full storage self-validation | **Tier-1 only** (KubeVirt `sig-storage`) |
| `TEST_SUITES=tier2` | Broader / related coverage | One opaque blob: **all** SIGs + Windows gated separately |
| Windows | Explicit, understandable opt-in | Buried inside Tier-2 / golden-image side effects |

Tier-1 and Tier-2 are two test systems (KubeVirt/ginkgo vs OVT/pytest), written by different groups. Partners care about **which domain works**, not which framework runs.

Self Validation is a **trusted subset** that shows the main things work — not the full QE suite. Naming and filters should reinforce that.

---

## Principles

1. **Domain first** — Storage / Compute / Network is the primary selector.
2. **Domain = full domain self-validation** — bare `storage` means Tier-1 + Tier-2 storage.
3. **EULA drives Windows** — Accept Windows EULA adds `tier2/windows`; no need to understand the Tier-2 blob.
4. **Hide framework names in UI** — do not lead with Tier-1 / Tier-2 (or Basic / Complete).
5. **Keep power-user escape hatches** — `tier1/<sig>` and `tier2/<sig>` stay for automation and advanced use.
6. **Fail closed for Windows** — Windows selected without a golden image must fail, never pass empty.

---

## Partner UX

### Primary controls

- Domain checkboxes: **Storage**, **Compute**, **Network** (SSP if exposed)
- Toggle: **Accept Windows EULA**

### Mapping

| UI selection | `TEST_SUITES` sent by UI | What executes |
|--------------|--------------------------|---------------|
| Storage | `storage` | `tier1/storage` + `tier2/storage` |
| Storage + EULA | `storage` + `ACCEPT_WINDOWS_EULA=true` | above + `tier2/windows` |
| Compute | `compute` | `tier1/compute` + `tier2/compute` |
| Network | `network` | `tier1/network` + `tier2/network` |
| Storage + Compute + EULA | `storage,compute` + EULA | union of domains + Windows |
| EULA only (no domain) | **TBD** — recommend require a domain, or allow Windows-only via `tier2/windows` | see Open questions |

### Advanced (optional, not MVP)

API / advanced UI may still expose:

- Domain — Tier-1 only → `tier1/<sig>`
- Domain — Tier-2 only → `tier2/<sig>`
- Windows only → `tier2/windows` (+ EULA / golden image)

### Why not Basic / Complete?

PM suggested customer-friendly depth labels. That framing is misleading here:

- Tier-1 ≠ “basic” and Tier-2 ≠ “complete”
- They are different repos / frameworks / ownership
- Self Validation already runs a curated subset (~conformance), not “everything”

Prefer domain language. If depth is needed later, use neutral copy such as “KubeVirt suite” / “OVT suite” in an Advanced section — still not as the primary filter.

---

## Before → After

| Input | Today / PR #116 | Proposed (SIG-first) |
|-------|-----------------|----------------------|
| `storage` | Tier-1 storage only | **Tier-1 + Tier-2 storage** |
| `compute` / `network` | Tier-1 only | **Tier-1 + Tier-2 for that SIG** |
| `ssp` | Tier-1 ssp | Unchanged (no Tier-2 ssp today) |
| `tier1/storage` | Tier-1 storage | Unchanged |
| `tier2/storage` | Tier-2 storage | Unchanged |
| `tier2` | All Tier-2 path modules (no Windows by itself) | Unchanged |
| EULA (`ACCEPT_WINDOWS_EULA=true`) | Adds `tier2/windows` | Unchanged |
| Default `compute,network,storage,ssp,tier2` | Full coverage as today | Same intent (may dedupe overlapping Tier-2) |

**Intentional break:** bare domain names expand to full SIG coverage. That is the CNV-100623 fix. Jobs that need Tier-1 only must use `tier1/<sig>`.

---

## API / suite catalog

Shared resolver: [`scripts/test-suites.sh`](https://github.com/openshift-cnv/ocp-virt-validation-checkup/blob/feat/test-suites-filtering/scripts/test-suites.sh)  
Consumers: `generate`, `entrypoint`, Tier-2 runner.

### Domain aliases (partner-facing)

| Value | Resolves to |
|-------|-------------|
| `storage` | `tier1/storage` + `tier2/storage` |
| `compute` | `tier1/compute` + `tier2/compute` |
| `network` | `tier1/network` + `tier2/network` |
| `ssp` | `tier1/ssp` |

### Explicit suites

| Suite | Source | Filter |
|-------|--------|--------|
| `tier1/compute` | KubeVirt | `sig-compute` |
| `tier1/network` | KubeVirt | `sig-network` |
| `tier1/storage` | KubeVirt | `sig-storage` + `StorageCritical` |
| `tier1/ssp` | ssp-operator | ssp suite |
| `tier2/compute` | OVT | `tests/virt/` + `conformance` |
| `tier2/storage` | OVT | `tests/storage/` + `conformance` |
| `tier2/network` | OVT | `tests/network/` + `conformance` |
| `tier2/infrastructure` | OVT | `tests/infrastructure/` + `conformance` |
| `tier2/windows` | OVT | `conformance` + `windows` (golden-image gated) |
| `tier2` | OVT | unrestricted path modules; **does not** include Windows by itself |

There is **no** `tier1/windows`. Windows is Tier-2 only.

### Examples

```bash
# Partner domain selection
TEST_SUITES=storage
TEST_SUITES=storage,compute

# Advanced / automation
TEST_SUITES=tier1/storage
TEST_SUITES=tier2/storage
TEST_SUITES=tier1/storage,tier2/storage,tier2/windows
```

### Resolution flow

```mermaid
flowchart TD
  A[TEST_SUITES] --> B[Validate tokens]
  B --> C[Expand domain aliases<br/>storage → tier1+tier2 storage]
  C --> D{ACCEPT_WINDOWS_EULA?}
  D -->|yes| E[Add tier2/windows]
  D -->|no| F[Resolved suite sets]
  E --> F
  F --> G[Tier-1 runners]
  F --> H[Tier-2 pytest]
  H --> I{Windows included?}
  I -->|with path SIGs| J[Split phases: path non-Windows<br/>then cross-module Windows<br/>merge JUnit]
  I -->|windows-only / unrestricted| K[Single phase with Windows]
  I -->|no| L[Path filter; exclude Windows]
```

---

## Windows + EULA

| Rule | Behavior |
|------|----------|
| EULA on | Always add `tier2/windows` |
| Golden image required | Windows without image → **hard fail** (no green empty run) |
| Mixed path SIGs + Windows | Split Tier-2 into path-scoped non-Windows phase, then cross-module Windows; merge JUnit |
| Legacy `tier2` alone | Path modules only; EULA still adds Windows |

| Example | Result |
|---------|--------|
| `storage` | T1 + T2 storage |
| `storage` + EULA | T1 + T2 storage + Windows |
| `tier2/storage` + EULA | T2 storage + Windows |
| `tier1/storage` + EULA | T1 storage + Windows |
| `tier2/windows` without image | Error |

---

## Gap vs PR #116

[#116](https://github.com/openshift-cnv/ocp-virt-validation-checkup/pull/116) already delivers:

- Hierarchical `tier1/<sig>` / `tier2/<sig>`
- First-class `tier2/windows`
- EULA auto-adds Windows
- Split-phase Windows + path SIGs
- Legacy `tier2` without Windows by default

**Still needed for SIG-first** (this proposal):

| Change | Detail |
|--------|--------|
| Alias semantics | `storage` / `compute` / `network` → Tier-1 **and** Tier-2 (today: Tier-1 only + warning) |
| Docs / README | Document domain = full SIG; `tier1/<sig>` for Tier-1-only |
| UI contract | Domain checkboxes map to bare domain values (+ EULA env) |
| Release note | Call out intentional behavior change for bare names |

No change required to the hierarchical suite catalog itself.

---

## Non-goals (this iteration)

- Merging Storage Checkup into Self Validation (different jobs/outputs; plan separately, e.g. 5.2)
- Exposing Tier-1 / Tier-2 (or Basic / Complete) as the primary UI filter
- Expanding beyond the curated self-validation / conformance subset

---

## Risks

| Risk | Mitigation |
|------|------------|
| Existing automation expects bare `storage` = Tier-1 only | Release note + `tier1/storage` escape hatch |
| “Complete” branding oversells coverage | Use domain language; avoid Basic/Complete |
| Windows + path SIGs miss tests | Keep split-phase + merged JUnit from #116 |
| Windows without image passes empty | Hard fail |
| OVT module paths drift | Single path map in `test-suites.sh` |

---

## Open questions

| # | Question | Recommendation |
|---|----------|----------------|
| 1 | Confirm SIG-first as partner UX? | **Yes** — domain checkboxes + EULA |
| 2 | Advanced Tier-1/Tier-2 in UI MVP? | **API-only first**; UI Advanced later if needed |
| 3 | EULA with no domain selected? | **Require a domain**, or treat as Windows-only only if UI explicitly offers it |
| 4 | Expose SSP as a domain checkbox? | Keep if already in UI; otherwise API/`ssp` only |

---

## Related

- Bug: [CNV-100623](https://redhat.atlassian.net/browse/CNV-100623)
- Feature PR: [#116](https://github.com/openshift-cnv/ocp-virt-validation-checkup/pull/116)
- Slack: Self Validation filter design
- Code: `scripts/test-suites.sh`, `scripts/entrypoint.sh`, `scripts/tier2/test-tier2.sh`, `manifests/run/generate.sh`
