# Changelog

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
