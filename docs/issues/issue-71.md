---
type: issue
state: open
created: 2026-10-06T10:19:23Z
updated: 2026-12-09T13:42:39Z
author: renovate[bot]
author_url: https://github.com/renovate[bot]
url: https://github.com/exoma-ch/brother-printer/issues/71
comments: 0
labels: none
assignees: none
milestone: none
projects: none
parent: none
children: none
synced: 2026-12-09T13:58:44.452Z
---

# [Issue 71]: [Dependency Dashboard](https://github.com/exoma-ch/brother-printer/issues/71)

This issue lists Renovate updates and detected dependencies. Read the [Dependency Dashboard](https://docs.renovatebot.com/key-concepts/dashboard/) docs to learn more.<br>[View this repository on the Mend.io Web Portal](https://developer.mend.io/github/exoma-ch/brother-printer).


---

> [!WARNING]
> Renovate failed to look up the following dependencies: `Failed to look up pypi package pillow: no-result`.
> 
> Files affected: `packages/brother_ptouch_driver/pyproject.toml`, `packages/brother_ptouch_label/pyproject.toml`, `pyproject.toml`

---


## Open

The following updates have all been created. To force a retry/rebase of any, click on a checkbox below.

 - [ ] <!-- rebase-branch=renovate/pin-dependencies -->[build(pip): pin dependencies](../pull/73) (`click`, `hatchling`, `pytest`, `pytest-cov`, `pyusb`, `rich`)
 - [ ] <!-- rebase-branch=renovate/ubuntu-26.x -->[ci(actions): update dependency ubuntu to v26](../pull/74)
 - [ ] <!-- rebase-branch=renovate/lock-file-maintenance -->[build(pip): lock file maintenance](../pull/75)
 - [ ] <!-- rebase-all-open-prs -->**Click on this checkbox to rebase all open PRs at once**

## Detected Dependencies

<details><summary>github-actions (3)</summary>
<blockquote>

<details><summary>.github/workflows/prepare-release-extension.yml (1)</summary>

 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/publish-release-extension.yml (2)</summary>

 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/release-extension.yml (1)</summary>

 - `ubuntu 22.04` → [Updates: `26.04`]

</details>

</blockquote>
</details>

<details><summary>pep621 (3)</summary>
<blockquote>

<details><summary>packages/brother_ptouch_driver/pyproject.toml (3)</summary>

 - `click >=8.1` → [Updates: `==8.4.1`]
 - `pillow >=10.1`
 - `pyusb >=1.2` → [Updates: `==1.3.1`]

</details>

<details><summary>packages/brother_ptouch_label/pyproject.toml (2)</summary>

 - `click >=8.1` → [Updates: `==8.4.1`]
 - `pillow >=10.1`

</details>

<details><summary>pyproject.toml (5)</summary>

 - `hatchling >=1.25` → [Updates: `==1.29.0`]
 - `pytest >=8.0` → [Updates: `==9.0.3`]
 - `pytest-cov >=4.0` → [Updates: `==7.1.0`]
 - `rich >=13.0.0` → [Updates: `==15.0.0`]
 - `pillow lock file @ 12.3.0`

</details>

</blockquote>
</details>

---

- [ ] <!-- manual job -->Check this box to trigger a request for Renovate to run again on this repository


