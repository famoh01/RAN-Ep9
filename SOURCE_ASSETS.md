# Source asset inventory

Inventory of the source bundles supplied through Google Drive. This repository does not contain the archive contents.

**Drive folder:** [RAN EP9](https://drive.google.com/drive/folders/1sUjgSWCrs5QSwEdaqR2F8L2S3Xs61igs)

| Name | Drive file ID | Reported size (bytes) | Approx. size | Modified (UTC) |
|---|---|---:|---:|---|
| `RAN-GS_EP9.rar` | `1KbzeG6uhe6omPzN1KBZmNczlpRpGWbeY` | 194,924,086 | 194.9 MB | 2026-12-18 |
| `RanThirdParty.rar` | `1uRtX-IwcutEfLONs2AhS92Zx1M_TFT-F` | 1,371,070,818 | 1.37 GB | 2026-12-18 |
| `Client EP9.rar` | `1exj-Gb_Nyzhb6RQUTCa2A1YI425TgMys` | 1,807,800,248 | 1.81 GB | 2026-12-18 |

All three archives together are about **3.37 GB** (decimal). The workspace's Drive transfer limit is 100 MiB per file. GitHub's normal Git file limit is 100 MB per file, so these archives are not appropriate for direct Git commits.

## Import and build status

- The Drive listing and metadata were checked; archive contents could not be downloaded into this workspace because they exceed its transfer limit.
- No archive was copied, altered, or made public as part of this import.
- No source files, build scripts, IDE projects, or required toolchain have been inspected. Therefore there is not yet a verified build recipe or compiled artifact.
- The GitHub repository is public. The Drive links require their existing Drive permissions; do not change sharing settings just to make this repository's links work.

## Recommended next steps

1. Download and extract the archives in a trusted local environment with adequate disk space. Review licensing and redistribution permissions, especially for `RanThirdParty.rar`.
2. Identify the server/client source projects, documented compiler versions, and any environment-specific configuration. Keep credentials, production endpoints, signing keys, and private configuration out of Git.
3. Import only files permitted for redistribution. Keep generated builds and large binary dependencies out of regular Git history. If versioning large files in GitHub is explicitly required, evaluate Git LFS quotas and repository policy first; LFS does not remove storage/bandwidth limits.
4. Add a reproducible build guide and build automation only after compiling and testing the actual source bundle.
