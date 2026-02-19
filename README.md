# SecureVault

**SecureVault** is a privacy-focused desktop file encryption tool for Windows built on modern, well-studied primitives:

- **AES-256-GCM** (authenticated encryption)
- **Argon2id** (password-based key derivation)
- Optional **keyfile** factor (mixed into the master key; SecureVault does not store or reveal keyfile usage)

This repository contains the **source code** for SecureVault **v2.0.1**.

## Threat model (what it tries to protect)

SecureVault is designed to protect files **at rest** against offline attackers who obtain a copy of the encrypted container(s), assuming:
- the attacker does **not** have your password and (if used) your keyfile
- the attacker can attempt password guessing (hence Argon2id)

It is **not** designed to defeat an attacker who already controls your running system (malware, keylogger, hostile admin, etc.).

## File format compatibility

SecureVault **v2.0.1** writes **SVLT v3** containers and can read legacy **SVLT v1/v2/v3** containers.

> Note: SecureVault intentionally does **not** store or display whether a keyfile was used. If you encrypt with a keyfile, you must keep it.

## Known limitations (documented, not vulnerabilities)

- **Secure delete**: overwriting cannot be guaranteed on SSDs, thin-provisioned storage, journaling FS, snapshots, etc.
- **Large files**: files larger than **2 GB** are not supported (in-memory design).
- **Folder encryption**: implemented via a temporary ZIP package.

## Build

### Requirements
- Windows 10/11 (64-bit)
- .NET SDK **8.0**
- Visual Studio 2022 (optional) or `dotnet` CLI

### CLI build
```powershell
dotnet restore
dotnet build -c Release
```

Portable build scripts are included:
- `build.bat`
- `build-portable.bat`
- `create-portable-release.bat`

## Security disclosures

See **SECURITY.md** for responsible disclosure.

## License (dual licensing)

SecureVault is **dual-licensed**:

1) **AGPL-3.0-only** (Open Source)
2) **Commercial license** (for closed-source / proprietary distribution)

See:
- `LICENSES/LICENSE-AGPL-3.0.txt`
- `LICENSES/LICENSE-COMMERCIAL.md`

If you need a commercial license, contact: **mpsecurevault@noxfarm.com**
