# Source asset inventory

The original source bundles are provided through Google Drive and are not committed to this GitHub repository.

**Drive folder:** [RAN EP9](https://drive.google.com/drive/folders/1sUjgSWCrs5QSwEdaqR2F8L2S3Xs61igs)

| Name | Drive file ID | Size (bytes) | Approx. size | Modified (UTC) |
|---|---|---:|---:|---|
| `RAN-GS_EP9.rar` | `1KbzeG6uhe6omPzN1KBZmNczlpRpGWbeY` | 194,924,086 | 194.9 MB | 2026-12-18 |
| `RAN-GS_EP9.rar.part000` | `1wtZf-tjZ9u8mqkJKysqjFXFWDkSwaLa_` | 104,857,600 | 100 MiB | 2026-12-20 |
| `RAN-GS_EP9.rar.part001` | `1aHpUUmgZpVfdBU8Kcz8uX9IGtaAXBDfg` | 90,066,486 | 85.9 MiB | 2026-12-20 |
| `RanThirdParty.rar` | `1uRtX-IwcutEfLONs2AhS92Zx1M_TFT-F` | 1,371,070,818 | 1.37 GB | 2026-12-18 |
| `Client EP9.rar` | `1exj-Gb_Nyzhb6RQUTCa2A1YI425TgMys` | 1,807,800,248 | 1.81 GB | 2026-12-18 |

The two Drive parts were downloaded and concatenated in order to reconstruct the original archive (194,924,086 bytes). The reconstructed RAR 5 archive passed UnRAR's integrity test (`All OK`) and extracted successfully. With the owner's approval, the verified archive has been split into four sub-50-MiB chunks under `github-source/` on the active GitHub branch so Actions can access it without a release upload. This makes the source bundle publicly accessible in that branch.

## Build findings

- The archive contains `Source/Smtm_2008.sln`, a Visual Studio 2008 solution, and projects such as `AgentServer_2008.vcproj` (Win32/MFC, output configured as `_bin/AgentServer.exe`).
- This workspace is Linux and cannot directly produce the Windows binary. A GitHub Actions workflow now attempts to use a Windows 2022 runner to upgrade the legacy solution and build `AgentServer` in Release/Win32.
- No prebuilt game/server `.exe` was present in the archive. The Actions run is the first build attempt; its success and artifact availability must be checked in the branch's Actions tab.
- Check redistribution rights for all third-party components before sharing the public source bundle.

The original archives total about **3.37 GB** (decimal). GitHub's normal Git file limit is 100 MB per file; avoid committing these bundles or generated binaries directly. If large-file hosting is explicitly required, check Git LFS storage and bandwidth quotas first.
