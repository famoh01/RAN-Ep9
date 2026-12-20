# RAN-GS EP9 source archive chunks

These four files are the byte-for-byte parts of the owner-provided `RAN-GS_EP9.rar`, staged so GitHub Actions can check them out without a single oversized Git blob.

Reassemble in lexicographic order (`part.000` through `part.003`):

```powershell
$parts = Get-ChildItem .\RAN-GS_EP9.rar.part.* | Sort-Object Name
$out = [System.IO.File]::Create('.\RAN-GS_EP9.rar')
try {
  foreach ($part in $parts) {
    $input = [System.IO.File]::OpenRead($part.FullName)
    try { $input.CopyTo($out) } finally { $input.Dispose() }
  }
} finally { $out.Dispose() }
```

Expected archive size: `194924086` bytes  
Expected SHA-256: `a3b64e6158d23ab58a2fbd2b5185081b035f10a5ae3091dd4a433906d1800fda`

The project uses a Visual Studio 2008 solution and MFC. The Actions workflow targets `AgentServer` first and tries the runner's legacy project converter when present; see the repository README and workflow check for build status/diagnostics.
