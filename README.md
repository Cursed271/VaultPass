<div align="center">

<img src="https://raw.githubusercontent.com/Cursed271/Cursed271/main/Banner.png" width="100%" alt="CursedSec Banner">

<h1>VaultPass</h1>

<strong>Your passwords. Your machine. Your control.</strong>

<br>

![Version](https://img.shields.io/badge/VERSION-1.0-C6ECE3?style=for-the-badge&labelColor=262626)
![Python](https://img.shields.io/badge/Python-CLI-C6ECE3?style=for-the-badge&labelColor=262626&logo=python&logoColor=C6ECE3)
![SQLite](https://img.shields.io/badge/Storage-SQLite-C6ECE3?style=for-the-badge&labelColor=262626)
![Licence](https://img.shields.io/badge/COE-1.1-C6ECE3?style=for-the-badge&labelColor=262626)

[Screenshots](#screenshots) · [Quick start](#quick-start) · [Walkthrough](#walkthrough) · [Menu](#menu) · [Storage](#storage) · [Libraries](#libraries) · [Troubleshooting](#troubleshooting) · [Licence](#licence)

</div>

---

## About VaultPass

I built VaultPass to explore a question that gets surprisingly interesting once you start writing the code. If you encrypt a password before saving it, where do you keep the password that unlocks it?

VaultPass is an educational Python password manager that runs in your terminal. It keeps account records in SQLite and uses your configured system keyring to store the master password. You can follow the entire process in [one Python file](VaultPass.py).

> **Use fictional credentials only.** Viewing, adding, editing or deleting an account can display every saved password in plain text. The terminal may retain that output in scrollback. Keep screen sharing off and never commit `VaultPass.db`.

> VaultPass was originally developed as my undergraduate graduation project at the University of Mumbai. I've made this repository a public archive to preserve the project in its educational context. Development has concluded, and I have no plans to introduce new features, release security patches, address bugs or provide ongoing maintenance.

## Screenshots

### VaultPass interface

[![VaultPass command-line interface](VaultPass.png)](VaultPass.png)

### Sample output

[![Example terminal output from VaultPass](Output.png)](Output.png)

## Quick start

Use Python 3.11 or 3.12 with pip, a writable project directory and a working [keyring backend](https://keyring.readthedocs.io/). On Linux, a desktop secret service may need to be installed and unlocked. A virtual environment isolates Python packages, but it still shares your user account's keyring.

Clone the repository or open a terminal in the folder containing [VaultPass.py](VaultPass.py) and [requirements.txt](requirements.txt). Skip the next two commands if you already have the files.

```bash
git clone https://github.com/Cursed271/VaultPass.git
cd VaultPass
```

**macOS or Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python VaultPass.py
```

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe VaultPass.py
```

Launch from the same directory each time. VaultPass opens `VaultPass.db` relative to your terminal's current directory.

## Walkthrough

1. On first launch, set a disposable master password. VaultPass saves it immediately, without a confirmation prompt.
2. Select **1** and enter `example.org`, `demo-user` and a fictional password. Check the row in the table and note its ID.
3. Select **2**, enter that ID and change the username to `demo-updated`. Press Enter at the other prompts to keep the website and password.
4. Select **6**, relaunch from the same folder and enter the same master password. Select **4** to confirm the edit persisted.
5. Select **3**, enter the ID and type `y` to remove the test record.

## Menu

| Key | Action | Behaviour |
|:---:|---|---|
| 1 | Add Accounts | Stores a website, username and encrypted password, then displays the vault. |
| 2 | Edit Accounts | Lists records and accepts an ID. Blank fields retain their existing values. |
| 3 | Delete Accounts | Lists records and asks for confirmation. Enter cancels deletion. |
| 4 | View Accounts | Displays IDs, websites, usernames and decrypted passwords. |
| 5 | Password Generator | Prints a password of the requested length. Saving it is a separate step. |
| 6 | Exit | Ends the session. |

The generator accepts whole numbers of **16 or more**. It uses Python's `secrets` module to select at least one uppercase letter, lowercase letter, digit and punctuation character, then shuffles the result. Entering text instead of a number can end the session.

## Storage

| Location | Contents |
|---|---|
| System keyring | The master password itself, under service `VaultPass` and account `MasterKey`. |
| SQLite table `accounts` | The numeric ID, website and username in plain text, plus the encrypted password. |
| Terminal | Decrypted records and generated passwords. Input masking only applies while typing passwords. |

<details>
<summary><strong>How VaultPass reads and writes a password</strong></summary>

1. On subsequent launches, `master_key()` checks the entered password against the keyring entry. An incorrect password ends the session.
2. `derive_key()` uses PBKDF2-HMAC-SHA256 with 1,000,000 iterations and a fixed salt to derive a 32-byte key.
3. `aes_encrypt()` applies PKCS7 padding and AES-256-CBC with a fresh 16-byte IV. It stores the IV and ciphertext together as Base64.
4. `display_accounts()` decrypts every row and renders the result using Rich.

Version 1.0 uses the same salt across installations and does not authenticate the ciphertext. It cannot reliably detect tampering. Use a maintained, independently reviewed password manager for real accounts.

</details>

## Libraries

VaultPass imports four third-party packages directly. The versions below match [requirements.txt](requirements.txt), which also pins supporting packages. Install the full file using the [quick start](#quick-start) commands.

| Package | Version | Role in VaultPass |
|---|---|---|
| [cryptography](https://pypi.org/project/cryptography/44.0.2/) | `44.0.2` | Derives the encryption key with PBKDF2-HMAC-SHA256 and handles AES-CBC encryption, decryption and PKCS7 padding. |
| [keyring](https://pypi.org/project/keyring/25.6.0/) | `25.6.0` | Reads and writes the master password using the configured credential store. |
| [pwinput](https://pypi.org/project/pwinput/1.0.3/) | `1.0.3` | Masks master and account passwords as you type them. |
| [rich](https://pypi.org/project/rich/14.0.0/) | `14.0.0` | Renders the menu, prompts, status messages and account table. |

### Python standard library

These modules ship with Python and require no separate pip installation.

| Modules | Role in VaultPass |
|---|---|
| `sqlite3` | Creates the database and reads, inserts, updates and deletes account records. |
| `secrets`, `string` | Select and shuffle characters from the password generator's character sets. |
| `base64` | Encodes the IV and ciphertext as text for SQLite and decodes them for decryption. |
| `os`, `time` | Supply random IV bytes, pause before returning to the menu and clear the terminal. |

<details>
<summary><strong>Notes on the archived dependencies</strong></summary>

The script imports `hashlib` but uses `cryptography` for key derivation. The requirements file also pins `tabulate`, although Rich renders the table. The pinned versions document the educational release and receive no maintenance from this project.

</details>

## Troubleshooting

| Symptom | What to check |
|---|---|
| No usable keyring backend | Run `python -m keyring diagnose` with the virtual environment's interpreter. Check that the OS credential store is available and unlocked. |
| The vault looks empty | Check the launch directory. Starting elsewhere can create another database while reusing the same keyring entry. |
| Setup appears again with an existing database | Stop before setting another master password. Check the OS user and keyring backend. A new password will not re-encrypt old records. |
| A deleted ID still seems wrong | Deletion can report success for a missing ID. Use **4** to verify the remaining rows. |

Keep `VaultPass.db*` and `.venv/` out of version control. If you share a bug report, reproduce it with dummy records and remove any sensitive output. Report security concerns privately through [CursedSec](https://www.cursedsec.com/).

## Licence

VaultPass is proprietary, source-available software licensed by Steven Pereira (@Cursed271), operating as CursedSec, under the **[CursedSec Ownership Edict (COE) v1.1](LICENSE)**. Archiving the repository leaves the licence for this release in effect.

| Topic | What the COE allows or requires |
|---|---|
| Permitted use | Run, test and inspect the software for internal, personal, educational, security research or defensive audit purposes. Only use systems and data you own, control or have explicit permission to assess. |
| Working copies | Download, clone, install or compile the software and keep reasonable, access-controlled working copies and backups for permitted use. |
| Findings | You retain ownership of your inputs and original findings. You may share those findings without distributing the software or protected third-party material, subject to the commercial restrictions. |
| Redistribution | The COE restricts redistribution, mirroring, repackaging, sublicensing and hosting copies for others. GitHub's independent viewing and forking rights remain in effect. |
| Commercial use | Offering VaultPass as a paid security product, commercial deliverable, managed service or SaaS requires a prior written licensing agreement. Incorporating protected portions into other products requires prior written permission. |
| Attribution | Keep copyright, attribution and proprietary notices intact. Third-party components retain their own licences and notices. |

**Warranty and liability.** VaultPass is provided “as is” and “as available”, without warranties to the extent permitted by law. Section 6 covers liability limits and indemnification. A breach automatically terminates the licensed rights described in Section 2. See Section 5 for the resulting obligations.

This summary covers the main terms. The [full licence](LICENSE) governs this release, subject to applicable law and any separate signed agreement. For licensing requests or exceptions, contact [CursedSec](https://www.cursedsec.com/) with the project name, version and intended use.

Copyright (c) 2025-2026 CursedSec. All rights reserved.

---

<div align="center">

<a href="https://www.cursedsec.com/">CursedSec</a> · <a href="https://github.com/Cursed271">Steven Pereira (@Cursed271)</a> · <a href="https://www.linkedin.com/in/cursed271/">LinkedIn</a>

<br>

<strong>#CursedWasHere</strong>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:262626,100:C6ECE3&height=100&section=footer" width="100%" alt="">

</div>

