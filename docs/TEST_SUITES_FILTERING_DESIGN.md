# Test Suites Filtering Redesign

<table>
<tr><td><b>Author</b></td><td>Ahmad Hafe</td></tr>
<tr><td><b>Status</b></td><td>In Review</td></tr>
<tr><td><b>Feature PR</b></td><td><a href="https://github.com/openshift-cnv/ocp-virt-validation-checkup/pull/116">#116</a></td></tr>
<tr><td><b>Bug</b></td><td><a href="https://redhat.atlassian.net/browse/CNV-100623">CNV-100623</a></td></tr>
</table>

---

## Summary

Redesign `TEST_SUITES` so partners select coverage by **domain** (Storage / Compute / Network).

Selecting `storage` runs full storage self-validation: Tier-1 + Tier-2 storage.  
Accepting the Windows EULA also adds Windows tests.

![SIG-first filtering](images/sig-first-test-suites-proposal.jpg)

## Motivation

Today `TEST_SUITES=storage` only runs KubeVirt Tier-1 storage. Partners reasonably expect full storage coverage. Tier-2 is one opaque blob across all SIGs, and Windows is buried inside it.

Tier-1 and Tier-2 are two test systems (KubeVirt vs OVT). Partners care about which domain works, not which framework runs.

### User Stories

As a storage partner, I want selecting **Storage** to run full storage self-validation (Tier-1 + Tier-2).

As a partner who accepts the Windows EULA, I want Windows tests included without understanding the Tier-2 blob.

## Goals

- Domain selection = full domain self-validation (`storage` → Tier-1 + Tier-2 storage)
- Windows added when the EULA is accepted
- Do not lead the UI with “Tier 1 / Tier 2” (or Basic / Complete)

---

## How It Works

The partner picks one or more domains in the UI. The tool expands each domain to that SIG’s Tier-1 and Tier-2 suites. If they accept the Windows EULA, Windows is added on top.

| Partner selects | What runs |
|-----------------|-----------|
| Storage | Tier-1 storage + Tier-2 storage |
| Storage + Accept Windows EULA | Above + Windows |
| Compute | Tier-1 compute + Tier-2 compute |
| Network | Tier-1 network + Tier-2 network |

```mermaid
flowchart TD
    A["Partner selects domain(s)"] --> B{"Accept Windows EULA?"}
    B -->|No| C["Run Tier-1 + Tier-2 for selected domain(s)"]
    B -->|Yes| D["Run Tier-1 + Tier-2 for selected domain(s)\n+ Windows"]
```

Shared parsing lives in [`scripts/test-suites.sh`](https://github.com/openshift-cnv/ocp-virt-validation-checkup/blob/feat/test-suites-filtering/scripts/test-suites.sh) and is used by `generate`, `entrypoint`, and Tier-2.

---

## Suite Reference

| Domain | What runs |
|--------|-----------|
| `storage` | KubeVirt storage (Tier-1) + OVT `tests/storage/` (Tier-2) |
| `compute` | KubeVirt compute (Tier-1) + OVT `tests/virt/` (Tier-2) |
| `network` | KubeVirt network (Tier-1) + OVT `tests/network/` (Tier-2) |
| `ssp` | ssp-operator tests (Tier-1) |

Windows is added when `ACCEPT_WINDOWS_EULA=true` (Tier-2 only; golden-image gated).

---

## Windows and EULA

`ACCEPT_WINDOWS_EULA=true` always adds Windows coverage.

| Input | Behavior |
|-------|----------|
| `storage` | Tier-1 + Tier-2 storage |
| `storage` + EULA | Tier-1 + Tier-2 storage + Windows |
| Windows without golden image | Fail (no green empty run) |

When Windows runs together with other Tier-2 path SIGs, Tier-2 is split into two phases (path-scoped non-Windows, then cross-module Windows) and the JUnit results are merged.

---

## Compatibility

Bare `storage` / `compute` / `network` change meaning from **Tier-1 only** to **Tier-1 + Tier-2**. That is intentional and fixes [CNV-100623](https://redhat.atlassian.net/browse/CNV-100623).

Legacy `tier2` still means unrestricted Tier-2 path modules and does not include Windows by itself. The default suite list keeps the same overall coverage intent as today.

---

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Existing jobs expect bare `storage` = Tier-1 only | Document the intentional behavior change in release notes |
| UI labels imply “complete” product validation | Use domain names; avoid Basic / Complete branding |
| Windows + path SIGs miss tests | Split phases and merge JUnit |
| Windows without golden image | Hard fail with a clear message |
| OVT module layout drifts | Keep one path map in `scripts/test-suites.sh` |

---

## Related

- [#116](https://github.com/openshift-cnv/ocp-virt-validation-checkup/pull/116) — TEST_SUITES filtering feature
- [CNV-100623](https://redhat.atlassian.net/browse/CNV-100623) — storage filter too narrow
