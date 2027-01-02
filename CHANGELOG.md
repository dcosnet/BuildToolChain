# Changelog

## [0.7.0] - 2027-01-01

### Added
- Target `cortex-x1` (ARM64, glibc), 25 targets in all: phones with
  Cortex-X1 + A55 cores such as the Pixel 6 and 7 (Google Tensor G1, G2),
  for Linux 5.10 and newer
- Target `cortex-a77` (ARM64, glibc): phones with Cortex-A77 + A55 cores
  such as the OnePlus 8 and 8 Pro (Snapdragon 865), for Linux 4.19 and
  newer
- Target `cortex-a73` (ARM64, glibc): phones with Cortex-A73 + A53 cores
  such as the OnePlus 5 and 5T (Snapdragon 835), for Linux 4.4 and newer.
  These cores are ARMv8.0 and cannot run programs built for `cortex-a55`.
  The compiler works around the Cortex-A53 errata 835769 and 843419 by
  default

## [0.6.0] - 2027-01-01

Current upstream releases, and toolchains that run on other machines.

### Changed
- binutils 2.47, GCC 16.2.0, glibc 2.44, MPC 1.4.1, Linux 7.3.11
- `cleanup.sh` knows `cortex-a55`
- The tools no longer link against libdebuginfod, libisl and libfl from the
  building machine. They need only its C library version or newer, and
  libzstd if it was there at build time. GCC's Graphite loop options
  (`-floop-nest-optimize` and similar) need libisl and are not available

### Fixed
- x86_64 targets finish: `objcopy` and `strip` of the new toolchain stopped
  with "Text file busy" when they came to stamp themselves, and no image
  was written. Stamping uses a copy of the tools

### Removed
- Target `tilegx`, 22 targets in all: neither musl nor the pinned Linux
  5.4 has Tile-Gx code, so it could not be built. The versions pinned for
  it are gone too; every target uses the same releases
- A patch to GCC's ARM float default that matched nothing;
  `--with-float=hard` sets it

## [0.5.0] - 2027-01-01

Cross targets build and run from start to finish: `cortex-a55` is new, and
the faults it brought to light are fixed for every target.

### Added
- Target `cortex-a55` (ARM64, glibc), 23 targets in all
- `--no-kernel` builds the toolchain without a kernel

### Fixed
- The final GCC takes the C library from `--with-sysroot` only.
  `--with-headers` and `--with-libs` copied it into `/usr/<target>` on the
  building machine, where later builds for that target linked against the
  old copy. BTC.sh stops at the start if such a copy is still there
- musl is built shared and static; the ARM libgcc needs `raise` from it
- musl targets build without libsanitizer, which needs glibc
- musl's loader link is relative, so it stays inside the sysroot
- The target's `libstdc++` and `libgcc_s` are linked into `usr/lib`, where
  the target's loader looks for them
- The installed cross compiler finds its own `as` and `ld`
- Kernel headers are installed for the target's architecture
- Binaries are stamped with an objcopy that knows their format; objdump
  reports "UNKNOWN" for foreign files without an error status
- Finished build trees are removed between stages, so the build fits in
  its 12 GB tmpfs

## [0.4.4] - 2026-12-28

One marker format for BTC.sh, sorcery-go 1.2.2 and Fester 0.4.0.

### Changed
- The build-step field of the `.note.BTC` note is `Step:`, the name
  sorcery-go uses since 1.2.1
- The manifest names the note's owner and type (`stamp_note_owner`,
  `stamp_note_type`)

### Documentation
- "File Markers" in the technical reference describes the note and the
  `user.btc.*` attributes byte for byte; the other two projects point to it
- The technical reference and `btc.sh.html` listed 19 targets; both now say
  22, with `broadwell` and `broadwell-ep`

## [0.4.3] - 2026-12-18

Version alignment: the git history's last commit is "BTC.sh 0.4.2"; this
tree carries further changes on top of it but still reported 0.4.2, while
the README and folder name said 0.4.1.

### Fixed
- `clear` runs only on an interactive terminal (`[[ -t 1 ]]`) and never
  aborts the script when the binary is missing
- AGPL acceptance prompt: returns early once accepted and records
  acceptance only on a validated `y`/`Y` answer
- README listed 19 targets; the registry has 22 — added the missing
  `broadwell` and `broadwell-ep` rows and corrected the counts
- README, quickstart and technical reference now all report 0.4.3
- Release toolchain missing after a build (symbols archived, no golden
  image): stamping ran with the kernel step's `LD_LIBRARY_PATH`, which puts
  the newly built, `-march`-tuned C library in front of the host's for every
  host tool, and an abort there printed nothing. Stamping and stripping is
  now its own step, `f_stamp_toolchain`, run with the caller's library path
- Golden image shipped gcc's `cc1`, `cc1plus`, `lto1` and `collect2`
  unstripped (only `bin` and `usr/bin` were processed); `sbin`, `usr/sbin`,
  `usr/libexec` and `${TARGET}/bin` are stripped too
- Strip and stamp failures were discarded (`|| true`), leaving unstripped
  binaries in the image; each ELF is now checked, scripts and data are
  skipped, and any failure stops the run with the file list before packaging
- Split symbols are stored by path (`symbols/<label>/usr/bin/gcc.debug`);
  same-named files in `bin` and `usr/bin` overwrote each other, and a second
  run over a stripped tree replaced the symbols with empty files
- `.note.BTC` held the whole stamp object file instead of a note (readelf
  reported an invalid note); only the section bytes are added. `%note`
  replaces `@note`, which ARM's assembler reads as a comment
- Golden image dropped the `user.btc.*` xattr stamps (tar without
  `--xattrs`)
- Golden image written under `.partial` and renamed when complete; xz
  limited to 50% of RAM
- Any abort prints the failing line, command and call stack (`ERR` trap)
- Manifest records `stripped` and `debug_symbols`
- Docs: tmpfs (not ramfs) cleanroom, stamp/strip step, xattr-preserving
  extraction, valid `getfattr` usage, note layout matching the code

## [0.4.2]

See git history (commit "BTC.sh 0.4.2").
