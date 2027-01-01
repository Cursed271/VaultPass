---
name: "VaultPass bug report"
about: "Report a reproducible problem using fictional accounts."
title: "[Bug] "
labels: ""
assignees: ""
---

<div align="center">

<img src="https://raw.githubusercontent.com/Cursed271/Cursed271/main/Banner.png" width="100%" alt="CursedSec Banner">

<h1>VaultPass · Bug Report</h1>

<strong>Your passwords. Your machine. Your control.</strong>

<br>

![Version](https://img.shields.io/badge/VERSION-1.0-C6ECE3?style=for-the-badge&labelColor=262626)
![Python](https://img.shields.io/badge/Python-CLI-C6ECE3?style=for-the-badge&labelColor=262626&logo=python&logoColor=C6ECE3)
![SQLite](https://img.shields.io/badge/Storage-SQLite-C6ECE3?style=for-the-badge&labelColor=262626)
![Licence](https://img.shields.io/badge/COE-1.1-C6ECE3?style=for-the-badge&labelColor=262626)

[Menu](https://github.com/Cursed271/VaultPass#menu) · [Storage](https://github.com/Cursed271/VaultPass#storage) · [Libraries](https://github.com/Cursed271/VaultPass#libraries) · [Troubleshooting](https://github.com/Cursed271/VaultPass#troubleshooting)

</div>

---

> **Public archive** · VaultPass was my undergraduate graduation project at the University of Mumbai. This template is here for reference. The repository is read-only, and I have no plans for further updates.

> **Use fictional data only.** Leave out passwords, database files, keyring exports and screenshots of the vault. Report security concerns privately through [CursedSec](https://www.cursedsec.com/).

## What went wrong?

Which menu option did you choose, and what happened next?

<!-- Replace this comment with a one-sentence summary. -->

<details>
<summary><strong>Example · A missing account gets a success message</strong></summary>

I chose **3 · Delete Accounts** in a test vault containing only ID 1. I entered ID 99 and confirmed with `y`. VaultPass printed “Account deleted successfully” even though no record matched that ID. I expected “No account found with that ID.”

</details>

## Test environment

| Detail | Your setup |
|---|---|
| VaultPass version or commit | |
| Operating system and version | |
| Python version | |
| Terminal | |
| Keyring backend, if known | |
| Test database | Fresh / Existing |

## Steps to reproduce

<!-- Include the menu number, fictional inputs and any restarts or directory changes. -->

1. Start with …
2. Select …
3. Enter …

## Expected and actual behaviour

**I expected** …

**VaultPass instead** …

<!-- If relevant, include only the sanitised error line. Remove usernames and local paths. -->

## Reproducibility

- [ ] Every time
- [ ] Occasionally
- [ ] Only once

---

<div align="center">

<a href="https://www.cursedsec.com/">CursedSec</a> · <a href="https://github.com/Cursed271">Steven Pereira (@Cursed271)</a> · <a href="https://www.linkedin.com/in/cursed271/">LinkedIn</a>

<br>

<strong>#CursedWasHere</strong>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:262626,100:C6ECE3&height=100&section=footer" width="100%" alt="">

</div>

