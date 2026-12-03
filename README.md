# RTX HDR Unlock

**English** | **[简体中文](README.zh-CN.md)**

RTX HDR Unlock fixes **1000-nit highlight clipping** in affected NVIDIA RTX HDR tone-mapping kernels. These kernels clip highlights around **1000 nits** even when the slider is set to **2000 nits**.

This project raises the internal highlight ceiling in memory to a true **2000 nits**, while keeping NVIDIA's original Oklab gamut-mapping path and normal brightness control intact.

## What Problem This Fixes

In affected kernels, setting peak brightness above 1000 nits (for example **2000 nits**) still hits an internal 1.0 normalized ceiling (`1.0 = 1000 nits`). Bright highlights flatten around **1000 nits**, and bright steps near white merge into the same value.

With this DLL loaded:

- The clipping ceiling in affected kernels increases to **2000 nits**.
- Your actual target peak still comes from your **NVIDIA App / RTX HDR Peak Brightness** setting.
- If your display is **2000 nits**, keep NVIDIA set to **2000**; it does **not** force every scene to 2000 nits.
- System driver files on disk are never modified.

## How to Use

### 1. Build or obtain `RtxHdrUnlock.dll`

One compiled binary works as a proxy DLL or as an `.asi` plugin.

### 2. Place it next to the game's main `.exe`

Copy `RtxHdrUnlock.dll` into the same folder as the target executable, then rename it to **one** DLL name that the game actually loads:

- `dxgi.dll` (good default for most DirectX 11 / 12 games)
- `winmm.dll`
- `version.dll`
- `winhttp.dll`
- `psapi.dll`

Or, if the game already uses an ASI Loader, rename it to any `.asi` name such as:

- `RtxHdrUnlock.asi`

### 3. Launch the game

When the file loads, it creates `RtxHdrUnlock.log` in the same folder and clears previous log contents on every new load:

- `DLL_LOADED`: the file was loaded into the process.
- `PATCH_READY` means every RTX HDR kernel copy this GPU can run passed verification. The log counts newly patched copies as `written`, previously patched copies as `already patched`, and copies with driver-managed peak brightness as `native_peak`. The `known` tier identifies byte-identical validated kernels. The `structural` tier identifies patch sites by their code structure.
- `REJECTED`: the GPU architecture or a kernel did not match the expected structure, so nothing was changed.

### Important Notes

- Do **not** overwrite a file that the game itself already ships in that folder, and do not overwrite an existing ReShade / Special K proxy. Pick another supported filename instead.
- `psapi.dll` is listed in Windows `KnownDLLs`. Normal name-based imports load Windows' system copy first, so `psapi.dll` only works when a host or loader explicitly loads the local file by full path. For ordinary game folder placement, prefer `dxgi.dll`, `winmm.dll`, `version.dll`, or `winhttp.dll`.
- `.asi` mode requires an ASI Loader that calls `InitializeASI` outside `DllMain` before RTX HDR initializes.
- To uninstall, close the game and delete the DLL / ASI file (and `RtxHdrUnlock.log` if present).

## How It Works

NVIDIA's `truehdr_drtm` CUDA kernel receives the user's configured peak brightness, divides it by `1000.0`, and uses that normalized value during tone mapping. In affected kernels, the Oklab gamut-mapping stage uses two hard-coded upper bounds for a `1000`-nit ceiling.

1. An upper domain tolerance check at `1.001` (`(1000 + 1) / 1000`).
2. Final channel clamp instructions capped at `1.0` (`1000 / 1000`).

Because of those constants, values above `1.0` are pulled back to roughly 1000 nits even when the kernel parameter requests 2000 nits.

`RtxHdrUnlock.dll` fixes this in process memory before RTX HDR runs:

1. In `DllMain`, it only records the module handle and writes the initial `DLL_LOADED` line to `RtxHdrUnlock.log`. It avoids heavy work inside the Windows loader lock.
2. On the first forwarded export call (or `InitializeASI`), it locates the active NVIDIA driver folder and, **before preloading driver modules**, scans `nvAIHDRx.dll` and `nvwgf2umx.dll` on disk for every embedded `truehdr_drtm` kernel, including **CUBIN** images (CUDA ELF) and **PTX** text. Discovery is independent of driver version, whole-DLL hash, and memory address.
3. For each copy this GPU can run, it first checks whether the full PTX matches the SHA-256 of a kernel verified to handle peak brightness natively. Every other copy must contain the 18 Oklab in-gamut tests against `1.001`, their `-0.001` tests, and the final `min(c, 1.0)` clamps on the same candidate channels. A mismatch rejects the whole patch.
4. After preloading the modules, it checks each usable copy in memory and changes the tolerance to `2.001` and the clamp to `2.0` in kernels with the fixed ceiling. In 635.05 it changes 36 constants in each of the two SM80 CUBIN copies and verifies both driver-managed PTX copies without writing to them.
5. Every write is verified by readback. If any step fails, all modified bytes and memory protections in both modules are rolled back automatically.

```mermaid
flowchart LR
  A[Game loads renamed DLL or ASI] --> B[First API call / InitializeASI]
  B --> C[Scan nvAIHDRx.dll and nvwgf2umx.dll on disk for truehdr_drtm CUBIN/PTX]
  C --> D[Verify native-peak PTX or locate the Oklab tolerance tests and clamps]
  D --> E[Preload modules and patch the located constants to 2000 nits]
  E --> F[Readback check and flush instruction cache]
  F --> G[Forward calls to real System32 DLL]
```

## How to Build

### Prerequisites

- Windows 10 / 11 x64
- Python 3 with `pefile` (`pip install pefile`)
- LLVM `clang-cl.exe` (`C:/Program Files/LLVM/bin/clang-cl.exe`)
- Visual Studio 2022 `ml64.exe` (or LLVM `llvm-ml64.exe`) and Windows SDK libraries

If your `clang-cl.exe` or `ml64.exe` is installed in a different path, update the two path variables at the top of `tools/build_proxy.ps1`.

### Build Command

Run from the repository root in PowerShell:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\build_proxy.ps1
```

The build script:

1. Runs `tools/generate_proxy_exports.py` against your local `System32` DLLs (`dxgi`, `winmm`, `version`, `winhttp`, `psapi`) to generate x64 assembly forwarding thunks (`analysis/proxy_build/universal/`).
2. Assembles the thunks, preserving integer registers (`RCX`, `RDX`, `R8`, `R9`), `XMM0–XMM3`, and caller stack arguments.
3. Compiles `src/proxy.cpp` into `dist/RtxHdrUnlock.dll`.

## Compatibility & Safety

- Verified NVIDIA x64 drivers include **616.92, 617.42, 621.01, 621.14, and 635.05**. Kernel copies shared by the first four versions are byte-identical. PTX first appeared in 621.01.
- In **635.05**, the SM80 CUBIN still clips highlights and the PTX handles the requested peak natively. On first initialization the log reports `2 written, 0 already patched` and `native_peak=2`. With a 2000-nit request on an RTX 4080 Laptop GPU, both the patched CUBIN and the stock PTX produced **1999.86 nits** of scRGB white.
- Recompiled fixed-ceiling kernels qualify for `tier=structural` when their gamut checks and clamps match. Driver-managed PTX requires an exact match to a validated copy. An unrecognized usable kernel rejects the entire patch and ordinary system DLL forwarding continues.
- Requires an **Ada (`SM 8.9`)** GPU, as before.
- After a driver update, `python tools/carrier_locator.py` shows what the DLL will do with the installed driver, and `python tools/carrier_locator.py --cuda-ab` (requires `numpy`) repeats the highlight check in a separate CUDA process.
