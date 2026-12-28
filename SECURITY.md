# Security Policy

## Official Downloads Only

Official `edup-next` releases are published **exclusively** on the GitHub [**Releases**](https://github.com/characterecho-sean/edup-next/releases) page of `characterecho-sean/edup-next`.

Every official release includes:

1. A `SHA256SUMS` manifest covering every `.zip` archive in that release.
2. Timestamped Authenticode signatures on the core binaries:
   - **CharacterEcho LLC** (Azure Artifact Signing): `XINPUT9_1_0.dll`, `edup-next-dxil\edup-next-dxil-worker.exe`, and `edup-next-dxil\dxilconv.dll`
   - **Microsoft Corporation**: `edup-next-dxil\dxcompiler.dll` and `edup-next-dxil\dxil.dll`

See [Verifying Your Download](README.md#verifying-your-download) in `README.md` for copy-paste verification commands.

## Beware of Malware Bots on GitHub Issues

Automated accounts frequently reply to GitHub issues on game-mod repositories pretending to offer a "fixed build", "patched DLL", "updated driver", or "workaround".

- **Never** download `.zip`, `.7z`, `.rar`, `.exe`, `.dll`, or `.msi` files posted in issue comments.
- **Never** open password-protected archives (such as `pass: 1234`) posted by commenters. Infostealers use archive passwords to bypass antivirus scanning.
- **Never** paste PowerShell (`irm ... | iex`, `powershell -enc ...`), `mshta`, `certutil`, or `curl | sh` commands from issue comments into a terminal or the Windows Run dialog.
- **Maintainers will never** distribute builds via external file hosts (MediaFire, Mega, Gofile, etc.), URL shorteners, password-protected archives, or another GitHub user's repository. Always verify that any official release comes from the [**Releases**](https://github.com/characterecho-sean/edup-next/releases) page and passes Authenticode signature verification for **CharacterEcho LLC**.

## Reporting Malicious Comments or Security Issues

- **Malicious or spam issue comments:** Use GitHub's **`...` -> Report content** menu on the comment so GitHub Trust & Safety can suspend the bot account, and leave a note if our automated filter missed it.
- **Security vulnerabilities in `edup-next`:** Do not post exploit details in a public issue. Use GitHub's private vulnerability reporting on the [**Security**](https://github.com/characterecho-sean/edup-next/security) tab if enabled, or open a brief issue asking for a private contact channel without including sensitive details.
