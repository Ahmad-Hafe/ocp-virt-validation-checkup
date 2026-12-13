# Test Suites Filtering Redesign

<table>
<tr><td><b>Author</b></td><td>Ahmad Hafe</td></tr>
<tr><td><b>Status</b></td><td>In Review — SIG-first proposal</td></tr>
<tr><td><b>Feature PR</b></td><td><a href="https://github.com/openshift-cnv/ocp-virt-validation-checkup/pull/116">#116</a></td></tr>
<tr><td><b>Bug</b></td><td><a href="https://redhat.atlassian.net/browse/CNV-100623">CNV-100623</a></td></tr>
</table>

---

## Summary

Redesign `TEST_SUITES` so partners select coverage by **domain (SIG)** first.

Selecting `storage` means **full storage self-validation**: Tier-1 + Tier-2 storage.  
Accepting the Windows EULA adds Windows coverage on top.

Internal Tier-1 / Tier-2 split stays in the API for power users and automation. The UI should not lead with “Tier 1 / Tier 2” wording.

Shared parsing lives in [`scripts/test-suites.sh`](https://github.com/openshift-cnv/ocp-virt-validation-checkup/blob/feat/test-suites-filtering/scripts/test-suites.sh) and is used by `generate`, `entrypoint`, and Tier-2.

## Motivation

Today `TEST_SUITES=storage` runs only KubeVirt Tier-1 storage. Partners reasonably expect full storage coverage. Tier-2 is one opaque blob across all SIGs, and Windows is buried inside that blob.

Tier-1 and Tier-2 are two test systems (KubeVirt/ginkgo vs OVT/pytest). Partners care about **which domain works**, not which framework runs.

### User Stories

As a storage partner, I want selecting **Storage** to run full storage self-validation (Tier-1 + Tier-2).

As a partner who accepts the Windows EULA, I want Windows tests included without picking a separate opaque `tier2` blob.

As an advanced user / automation, I still want to pin Tier-1-only or Tier-2-only when needed.

## Goals

- SIG-first partner UX: domain selection = full domain coverage
- Optional explicit `tier1/<sig>` / `tier2/<sig>` for granularity
- Windows as a first-class Tier-2 capability, driven mainly by EULA
- Clear docs: which repo / filter each suite runs
- Keep automation workable (explicit hierarchical values)

## Non-goals (this iteration)

- Merging the separate Storage Checkup into Self Validation (broader UI/BE change; plan separately, e.g. 5.2)
- Exposing “Tier 1 / Tier 2” as primary UI labels

---

## Proposed partner UX (SIG-first)

Primary UI controls:

- Domains: **Storage** / **Compute** / **Network** (and SSP if exposed)
- **Accept Windows EULA**

| Partner selection | What runs |
|-------------------|-----------|
| Storage | `tier1/storage` + `tier2/storage` |
| Storage + EULA | `tier1/storage` + `tier2/storage` + `tier2/windows` |
| Compute | `tier1/compute` + `tier2/compute` |
| Network | `tier1/network` + `tier2/network` |
| Multiple domains + EULA | union of domain suites + `tier2/windows` |

Optional advanced UI (not required for MVP):

- “Domain only — Tier-1”
- “Domain only — Tier-2”

Do **not** brand Tier-1/Tier-2 as Basic/Complete in the UI. They are different test systems, not a depth ladder for partners.

![SIG-first filtering: Storage + EULA resolves to Tier-1 storage, Tier-2 storage, and Windows](images/sig-first-test-suites-proposal.jpg)

---

## Suite model (API / BE)

| Suite | What runs |
|-------|-----------|
| `storage` | `tier1/storage` + `tier2/storage` |
| `compute` | `tier1/compute` + `tier2/compute` |
| `network` | `tier1/network` + `tier2/network` |
| `ssp` | `tier1/ssp` (no Tier-2 ssp equivalent today) |
| `tier1/compute` | KubeVirt `sig-compute` |
| `tier1/network` | KubeVirt `sig-network` |
| `tier1/storage` | KubeVirt `sig-storage` + `StorageCritical` |
| `tier1/ssp` | ssp-operator tests |
| `tier2/compute` | OVT `tests/virt/` + `conformance` |
| `tier2/storage` | OVT `tests/storage/` + `conformance` |
| `tier2/network` | OVT `tests/network/` + `conformance` |
| `tier2/infrastructure` | OVT `tests/infrastructure/` + `conformance` |
| `tier2/windows` | `conformance` + `windows` (golden-image gated) |
| `tier2` | unrestricted Tier-2 path modules (legacy blob); does **not** include Windows by itself |

There is **no** `tier1/windows`. Windows is Tier-2 only.

### Syntax

```bash
# Partner / default domain selection (full SIG coverage)
TEST_SUITES=storage
TEST_SUITES=storage,compute

# Explicit granularity (advanced / automation)
TEST_SUITES=tier1/storage
TEST_SUITES=tier2/storage
TEST_SUITES=tier1/storage,tier2/storage,tier2/windows
```

### Flow

```mermaid
flowchart LR
  A[TEST_SUITES] --> B[Resolve domain aliases]
  B --> C{EULA?}
  C -->|yes| D[Add tier2/windows]
  C -->|no| E[Tier1 runners]
  D --> E
  D --> F[Tier2 pytest]
  E --> F
  F --> G{Windows will run?}
  G -->|yes + path SIGs| H[Split: path phase then cross-module Windows]
  G -->|yes windows-only / unrestricted| H2[Single phase with Windows]
  G -->|no| I[Path filter + exclude Windows]
```

---

## Windows and Accept EULA

The UI **Accept Windows EULA** control sets `ACCEPT_WINDOWS_EULA=true`:

- Always adds `tier2/windows`
- Triggers golden-image setup when Windows is selected
- Windows-only without a golden image **fails** (no green empty run)
- When Windows runs together with path SIGs, Tier-2 splits into two phases: path-scoped non-Windows, then cross-module Windows (merged JUnit), so Windows tests outside those modules are not dropped

| Input | Behavior |
|-------|----------|
| `storage` | Tier-1 + Tier-2 storage |
| `storage` + EULA | Tier-1 + Tier-2 storage + Windows |
| `tier2/storage` + EULA | Tier-2 storage + Windows |
| `tier1/storage` + EULA | Tier-1 storage + Windows |
| `tier2/windows` without image | Error |
| legacy `tier2` alone | all Tier-2 path modules; EULA still adds Windows |

---

## Alias resolution (behavior change)

| Value | Resolves to |
|-------|-------------|
| `storage` / `compute` / `network` | `tier1/<sig>` **and** `tier2/<sig>` |
| `ssp` | `tier1/ssp` |
| `tier1/<sig>` | that Tier-1 suite only |
| `tier2/<sig>` | that Tier-2 suite only |
| `tier2` | unrestricted Tier-2 path modules (`compute`/`storage`/`network`/`infrastructure`); does **not** include Windows |
| default `compute,network,storage,ssp,tier2` | full domain coverage (compat intent preserved; exact expansion may dedupe Tier-2) |

### Compat note

This **changes** today’s meaning of bare `storage` / `compute` / `network` (Tier-1 only → full SIG). That is intentional: it fixes [CNV-100623](https://redhat.atlassian.net/browse/CNV-100623). Jobs that truly need Tier-1 only must switch to `tier1/<sig>`.

---

## Risks and mitigations

| Risk | Mitigation |
|------|------------|
| Existing jobs used bare `storage` expecting Tier-1 only | Document breaking alias change; provide `tier1/storage` escape hatch; release note |
| UI implies “Complete” means full product validation | Avoid Basic/Complete branding; domains = trusted self-validation subset |
| Windows + path SIGs under-collect | Split phases: path-scoped non-Windows, then cross-module Windows; merge JUnit |
| Windows-only with no image | Hard fail with a clear message |
| Malformed lists (`tier1/compute,`) | Reject leading / trailing / duplicate commas |
| OVT module layout drifts | One path map in `scripts/test-suites.sh` |

---

## Open decisions

1. Confirm PM/UI alignment on SIG-first as the primary partner model.
2. Whether Advanced “Tier-1 only / Tier-2 only” appears in UI MVP or API-only initially.
3. Whether selecting EULA with no domain selected should imply Windows-only or require an explicit domain.

---

## Related

- Feature PR: [#116](https://github.com/openshift-cnv/ocp-virt-validation-checkup/pull/116)
- Bug: [CNV-100623](https://redhat.atlassian.net/browse/CNV-100623)
- Slack: Self Validation filter design
- Code: `scripts/test-suites.sh`, `scripts/entrypoint.sh`, `scripts/tier2/test-tier2.sh`, `manifests/run/generate.sh`
