# edup-next

Public release repository for **edup-next** -- a Direct3D 12 renderer, native OpenXR VR bridge, and temporal upscaler suite for **Elite Dangerous (Live / Odyssey)**, delivered as a single drop-in DLL (`XINPUT9_1_0.dll`).

> **Alpha software.** `edup-next` replaces the game's renderer and patches the running game in memory. Expect crashes and visual faults. You use it at your own risk, including any action Frontier Developments may take under its EULA or Terms of Use. You can turn it off at any time: see [Disabling, Uninstalling, & Crash Recovery](#disabling-uninstalling--crash-recovery).

## Supported Game Build

- **Supported build:** Elite Dangerous Live / Odyssey **build 337764** (`VersionInfo.txt` `"Version"` field ending in `.337764`).
- **Safe stand-down:** `XINPUT9_1_0.dll` checks that `EliteDangerous64.exe` is the supported build before writing any game memory, and checks each patch site before changing it. On any other build (such as immediately after a game patch), `edup-next` stands down automatically and only forwards XInput controller calls.

## Remove Conflicting Wrappers First

Before installing `edup-next`, remove **ED-UP** (ED Unofficial Patch) and any other D3D11 or DXGI wrapper DLLs from your `elite-dangerous-odyssey-64` folder:

- If you installed ED-UP with its launcher, run **Uninstall** in the ED-UP launcher first. Removing the launcher from Windows' installed apps list does not remove ED-UP from the game folder.
- Delete any remaining foreign `d3d11.dll` and `dxgi.dll` files (ED-UP, ReShade, 3Dmigoto, or wrapper-based EDHM). ED-UP must still be uninstalled: even when its `d3d11.dll` is ignored, it starts with the game and keeps changing it, VR Supersampling included. A wrapper-based mod such as EDHM has no effect under Direct3D 12.
- If ED-UP's `openvr_api.dll` is still in `Openvr\win64`, delete it and rename `openvr_api_orig.dll` back to `openvr_api.dll`. If there is no `openvr_api_orig.dll`, verify game files in Steam / Epic / Frontier instead.

A leftover `d3d11.dll` no longer makes `edup-next` stand down in most cases: it ignores that file and uses Windows' own Direct3D 11 (the game still loads the leftover DLL, so anything it hooked or patched when it loaded stays active). A foreign `dxgi.dll` still does: `edup-next` does not turn on Direct3D 12, and the game keeps running on Direct3D 11 through that wrapper.

## Download & Install (Windows)

1. Go to [**Releases**](../../releases) and download:
   - **`edup-next-<version>.zip`** (required core package: `XINPUT9_1_0.dll`, `edup-next-openxr-loader.dll`, `edup-next-openxr-loader.LICENSE.txt`, `edup-next-dxil\` containing `edup-next-dxil-worker.exe`, `dxilconv.dll`, `dxcompiler.dll`, `dxil.dll`, `LICENSE-LLVM.txt`, `LICENSE-MS.txt`, `dxilconv-LICENSE.txt`, and `dxilconv-ThirdPartyNotices.txt`, plus `README.txt`, `LICENSE.txt`, and `THIRD-PARTY-NOTICES.txt`)
   - Any optional temporal upscaler packs you want to use (Native TAA and CAS/RCAS sharpening are built into the core zip and need no extra pack; each optional vendor pack ships unmodified vendor runtime DLLs under that vendor's own license inside `edup-next-upscalers\<vendor>\`):
     - **`edup-next-dlss-<ver>.zip`** -- NVIDIA DLSS (NVIDIA RTX GPUs; NVIDIA RTX SDKs License)
     - **`edup-next-fsr-<ver>.zip`** -- AMD FidelityFX Super Resolution (AMD / NVIDIA / Intel; AMD FidelityFX SDK Binary Redistribution License -- binary form only, no reverse engineering)
     - **`edup-next-xess-<ver>.zip`** -- Intel XeSS (Intel / NVIDIA / AMD; Intel Simplified Software License)
     - **`edup-next-dittosr-<ver>.zip`** -- DittoSR lightweight temporal upscaler (MIT License + third-party notices)

     A release may leave out some of these packs; use the ones attached to it.
2. Close Elite Dangerous and its launcher.
3. Open your `elite-dangerous-odyssey-64` folder (where `EliteDangerous64.exe` lives):
   - **Steam:** `C:\Program Files (x86)\Steam\steamapps\common\Elite Dangerous\Products\elite-dangerous-odyssey-64` (or your Steam library drive)
   - **Epic Games:** `C:\Program Files\Epic Games\EliteDangerous\Products\elite-dangerous-odyssey-64`
   - **Frontier Standalone:** `%LOCALAPPDATA%\Frontier_Developments\Products\elite-dangerous-odyssey-64`
4. Extract **`edup-next-<version>.zip`** directly into `elite-dangerous-odyssey-64` next to `EliteDangerous64.exe`.
5. *(Optional)* Extract any upscaler zip(s) into the **same** `elite-dangerous-odyssey-64` folder. Each archive unpacks into `edup-next-upscalers\<vendor>\`.

## Install on Linux (Proton)

Proton has been tested on one Linux handheld with an Intel Arc GPU. Other Linux systems, including Steam Deck, are untested.

1. Extract `edup-next-<version>.zip` (and any optional upscaler packs) into `.../steamapps/common/Elite Dangerous/Products/elite-dangerous-odyssey-64`.
2. In Steam, open **Elite Dangerous -> Properties -> General -> Launch Options** and set:

   ```sh
   WINEDLLOVERRIDES="xinput9_1_0=n,b" %command%
   ```

## VR (OpenXR)

VR runs through `edup-next-openxr-loader.dll` on whichever OpenXR runtime is active on your system. Testing has been with SteamVR and Pimax OpenXR, and some with Meta Quest Link and Virtual Desktop. Other OpenXR runtimes are untested. Leave the game's original `openvr_api.dll` untouched. In VR the full spectrum scanner opens as a panel in your cockpit: the row `VR Panel: FSS` in the Graphics options turns it off, and an empty file `edup-next.no-vr-fss-panel` next to `XINPUT9_1_0.dll` keeps it out.

## VRAM & Graphics Settings

If you are tuning settings for a 6 GB, 8 GB, 12 GB, or 16 GB GPU (flat screen or VR) — or wondering why lowering Texture Quality barely changes your VRAM monitor — see the [VRAM & Graphics Settings Guide](VRAM_GUIDE.md).

## Verifying Your Download

Every release attaches a `SHA256SUMS` file covering all release `.zip` archives. Core binaries are Authenticode-signed:

- **CharacterEcho LLC** (Azure Artifact Signing): `XINPUT9_1_0.dll`, `edup-next-dxil\edup-next-dxil-worker.exe`, and `edup-next-dxil\dxilconv.dll`
- **Microsoft Corporation**: `edup-next-dxil\dxcompiler.dll` and `edup-next-dxil\dxil.dll`

- **Verify zip checksums (PowerShell):**
  ```powershell
  Get-Content .\SHA256SUMS | ForEach-Object {
      if ($_ -match '^([0-9a-fA-F]{64})  (.+)$' -and (Test-Path -LiteralPath $Matches[2])) {
          $got = (Get-FileHash -Algorithm SHA256 -LiteralPath $Matches[2]).Hash.ToLowerInvariant()
          if ($got -ne $Matches[1].ToLowerInvariant()) { throw "MISMATCH: $($Matches[2])" }
          Write-Host "OK: $($Matches[2])"
      }
  }
  ```
- **Verify zip checksums (Linux / Git Bash):**
  ```sh
  sha256sum -c --ignore-missing SHA256SUMS
  ```
- **Verify Authenticode signatures on core binaries (Windows PowerShell):**
  ```powershell
  Get-AuthenticodeSignature .\XINPUT9_1_0.dll, .\edup-next-dxil\edup-next-dxil-worker.exe, .\edup-next-dxil\dxilconv.dll, .\edup-next-dxil\dxcompiler.dll, .\edup-next-dxil\dxil.dll | Format-List Path, Status, StatusMessage, SignerCertificate
  ```
  `Status` should read `Valid` with a timestamped signer certificate (`O=CharacterEcho LLC` for `XINPUT9_1_0.dll`, `edup-next-dxil-worker.exe`, and `dxilconv.dll`; `Microsoft Corporation` for `dxcompiler.dll` and `dxil.dll`).

## Disabling, Uninstalling, & Crash Recovery

- **Temporary disable:** Create an empty file named `edup-next.disable` next to `XINPUT9_1_0.dll`. Delete it to re-enable `edup-next`.
- **The game crashes or will not start:** Create an empty file named `edup-next.disable` next to `XINPUT9_1_0.dll` to run stock Direct3D 11. `edup-next` does not do this by itself: after a crash, the next launch uses Direct3D 12 again.
- **HUD preview pictures:** the HUD customizer's preview keeps pictures of your own cockpit panels in `%LOCALAPPDATA%\edup-next\hud-preview\` (they show what your panels show, such as your commander's name, credits and chat). They stay on your PC and you may delete the folder at any time. An empty file named `edup-next.no-hud-preview-library` next to `XINPUT9_1_0.dll` turns them off.
- **Uninstall:** With the game closed, delete `XINPUT9_1_0.dll`, `edup-next-dxil\`, `edup-next-openxr-loader.dll`, `edup-next-openxr-loader.LICENSE.txt`, `README.txt`, `LICENSE.txt`, `THIRD-PARTY-NOTICES.txt`, `edup-next-upscalers\`, `edup-next-logs\`, `edup-next.log-cap`, `edup-next.log-keep`, and `edup-next.disable` (plus `edup-next.log`, `edup-next.prev.log` and `edup-next.backend12.failed` if an earlier version left them) from `elite-dangerous-odyssey-64` (and, for a clean slate, `%LOCALAPPDATA%\edup-next\`, which holds saved settings, caches, and fallback logs).

## Reporting Crashes & Bugs

> **Security warning (beware of malware bots):** Official `edup-next` builds are published **only** on the [**Releases**](../../releases) page and are Authenticode-signed by **CharacterEcho LLC**. Never download `.zip`/`.exe`/`.dll` files, password-protected archives, or PowerShell/terminal commands posted by commenters on issues. See [SECURITY.md](SECURITY.md).

Open an issue on the [**Issues**](../../issues) tab using the **Crash** or **Bug Report** form, and attach the whole **`edup-next-logs` folder, zipped**:

- The folder is next to `EliteDangerous64.exe` (or `%LOCALAPPDATA%\edup-next\logs` if the game folder is not writable).
- By default only the current game session and the previous one are kept. A launch that lasts under a minute does not count as a session; the newest two of those are kept as well. Zip the folder soon after the problem: later launches delete it.
- To keep more, create `edup-next.log-keep` next to `XINPUT9_1_0.dll` holding the number of game sessions (2 to 64). It is a plain text file holding only the number; if you use Notepad, check that it did not add `.txt` to the name.
- The folder is limited to 16 MiB, or 8 MiB for each session kept. A file named `edup-next.log-cap` holding a number of MiB from 4 to 1024 replaces that limit.

## License (Proprietary -- Not Open Source)

`edup-next` is proprietary, closed-source software owned by **CharacterEcho LLC** (All Rights Reserved). It is **not** open source. Source code is available for review by Frontier Developments plc upon request.

- Official compiled binaries distributed through this repository are licensed solely for personal, non-commercial use under [LICENSE](LICENSE). Redistribution, re-hosting, modification, commercial use, and reverse engineering are prohibited except as stated in `LICENSE`.
- Bundled and optional third-party components (Khronos OpenXR Loader, Microsoft DirectX Shader Compiler / DXIL runtime components in `edup-next-dxil\`, and optional NVIDIA / AMD / Intel / DittoSR upscaler packs) remain governed by their own respective licenses as listed in `THIRD-PARTY-NOTICES.txt` and each package's license files. Use of `edup-next-dxil\dxil.dll` (Microsoft's DXIL validator) is subject to `edup-next-dxil\LICENSE-MS.txt`; installing `edup-next` means you agree to it.
- **No affiliation / Frontier EULA:** Not affiliated with, endorsed by, sponsored by, or supported by Frontier Developments plc, Valve Corporation, Microsoft Corporation, NVIDIA Corporation, Advanced Micro Devices, Inc., Intel Corporation, or The Khronos Group Inc. *Elite Dangerous* is a trademark and copyrighted work of Frontier Developments plc; no files or assets from it are distributed here. Users remain solely responsible for complying with Frontier Developments plc's EULA and Terms of Use.
