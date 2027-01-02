# BTC Quickstart — Version 0.7.0

A guide to building your first cross-toolchain with BTC.sh.

## 1. Prerequisites

| Requirement | Details |
|-------------|---------|
| Host OS     | Any Linux distribution with native GCC (Debian, Arch, Fedora, Source Mage, etc.) |
| Permissions | Root (EUID 0) — required for tmpfs mounting and forensic xattr stamping |
| Storage     | `/opt/BTC` — persistent location for logs, golden image tarballs, and source cache |
| RAM         | 8 GB minimum for x86_64 targets; 4 GB for ARM/MIPS targets |

## 2. The Pipeline

executes in four phases:

1. **Probe** — Silicon topology is scanned. Thread counts are computed from
   available RAM to prevent LTO thrashing. The target registry is loaded.
2. **Setup** — A volatile cleanroom (tmpfs) is provisioned at the configured
   mount point. Source tarballs are verified against their SHA-256 checksums.
3. **Build** — Core components are built sequentially:
   Binutils → Kernel Headers → GCC Stage 1 → C Library (glibc or musl) → GCC Stage 2 → Kernel.
   Both GCC stages are configured with `--with-arch=<march>` (and `--with-cpu=<march>`
   for x86_64 targets only) to default to the target microarchitecture.
4. **Stamp and strip** — Every ELF executable of the toolchain (including
   gcc's `cc1`/`cc1plus`/`lto1` under `usr/libexec`) gets the `.note.BTC`
   stamp and is stripped; its debug info goes to
   `/opt/BTC/symbols/<SYS_LABEL>/<path>.debug`. If any executable cannot be
   processed the run stops here and names it — no image is written.
5. **Package** — The stamped, stripped tree is compressed into the golden
   image tarball (xattr stamps included) next to a manifest JSON sidecar.

## 3. Build a Cross-Toolchain

```bash
# List all 25 available targets
sudo ./BTC.sh --list

# Build a cross-toolchain for AMD Zen3 (Ryzen 5000 / EPYC Milan)
sudo ./BTC.sh znver3

# Build for Intel Atom Tremont (Elkhart Lake)
sudo ./BTC.sh atom-tremont

# Build for ARM64 Cortex-A55 tablets, without a kernel
sudo ./BTC.sh cortex-a55 --no-kernel

# Build for ARM64 phones with Cortex-A73 + A53 cores (OnePlus 5 / 5T)
sudo ./BTC.sh cortex-a73 --no-kernel

# Build for ARM64 phones with Cortex-A77 + A55 cores (OnePlus 8 / 8 Pro)
sudo ./BTC.sh cortex-a77 --no-kernel

# Build for ARM64 phones with Cortex-X1 + A55 cores (Pixel 6 / 7)
sudo ./BTC.sh cortex-x1 --no-kernel

# Build for ARMv7 (Raspberry Pi 2/3 32-bit)
sudo ./BTC.sh armv7

# Build a host-optimized native toolchain
sudo ./BTC.sh --native
```

## 4. Verify the Golden Image

After a successful build, the golden image tarball and its manifest are written
directly to `/opt/BTC/` (the manifest uses the `${SYS_LABEL}-manifest.json`
naming convention; the golden image uses `${SYS_LABEL}-toolchain-golden.tar.xz`):

```bash
# List available golden images
ls -la /opt/BTC/*-toolchain-golden.tar.xz /opt/BTC/*-manifest.json

# Inspect the manifest
cat /opt/BTC/DCOSNET-AMD-ZNVER3-AVX2-CROSS-manifest.json
```

The manifest contains structured metadata: target ID, architecture, C library,
microarchitecture, ISA tier, cross-compiler triple, signature tier, and build
configuration flags.

## 5. Forensic Stamp Verification

Every executable of a BTC-built toolchain (gcc, cc1, as, ld, ...) carries the
`.note.BTC` ELF section. Extract the image with `--xattrs` to keep the
filesystem stamps too:

```bash
mkdir -p /opt/BTC/DCOSNET-HASWELL-AVX2-LTO
tar --xattrs --xattrs-include='user.btc.*' -xJf \
    /opt/BTC/DCOSNET-HASWELL-AVX2-LTO-toolchain-golden.tar.xz \
    -C /opt/BTC/DCOSNET-HASWELL-AVX2-LTO

# Read the ELF note
readelf -n /opt/BTC/DCOSNET-HASWELL-AVX2-LTO/usr/bin/x86_64-dcosnet-linux-gnu-gcc | grep -A3 DCOSNET

# Read the four xattr stamps
getfattr -d -m '^user\.btc\.' /opt/BTC/DCOSNET-HASWELL-AVX2-LTO/usr/bin/x86_64-dcosnet-linux-gnu-gcc
```

The image is the release toolchain (stripped). To debug a toolchain crash,
point gdb at the split symbols: each binary's `.gnu_debuglink` names
`<file>.debug`, found under `/opt/BTC/symbols/<SYS_LABEL>/` at the binary's
path inside the image (`set debug-file-directory`, or copy the `.debug` file
next to the binary).

## 6. Integration with Sorcery-Go and Fester

BTC golden images are automatically detected by both Sorcery-Go
(`pkg/toolchain/btc.go`, `btcstamp.go`) and Fester (`backend/toolchain/btc.py`). Place the
extracted toolchain at `/opt/BTC/<SYS_LABEL>/` and the integration layer
probes the manifest, configures build environment variables (CC, CXX, CFLAGS,
LDFLAGS), and verifies stamps on build outputs.

## 7. Source Cache

BTC.sh caches downloaded source tarballs in `/opt/BTC/src/`. If a tarball
is already present and its integrity check passes, it is not re-downloaded.
Keep the cache directory intact between builds to avoid unnecessary load on
upstream mirrors.