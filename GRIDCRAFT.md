# GridCraft SDK extensions for WinSafe 0.0.29

This branch starts at upstream WinSafe commit
`71ed88c2a0d18b03ee452f6d4261f4c22f443483` (version 0.0.29).
The corresponding crates.io archive has SHA-256
`9ef0ffc427f045c0cc9ebffd6f4f91153dcd2a1547b5c3c29ee3f541e16e95c6`.
The original MIT licence and copyright remain in `LICENSE.md`.

The code changes reproduce the extensions previously present in the paired
GridCraft and craft-vba community repositories. They do not add new behaviour:

- `GetClassFile` and `GetActiveObject` support existing COM object lookup.
- `invoke_put_indexed` supports indexed property PUT and PUTREF assignments.
- `Variant::Nothing` and `Variant::nothing()` preserve null Automation values,
  including the existing null-dispatch regression test.
- `LockFileRegion` and `UnlockFileRegion` wrap borrowed standard-library file
  handles without taking ownership of them.
- `GetACP`, `GetUserDefaultLCID` and `LocaleAnsiCodePage` preserve the existing
  regional conversion code. These were absent from the older 180-line patch.

The source-preservation commit `51152ceae9e97fc87c116911356c0c71a4dc86f3`
matches the former vendor source after CRLF/LF normalization. The review follow-up
adds only SAFETY explanations to the existing native blocks and guards.
Upstream line endings are retained in this fork. The upstream Git manifest is
equivalent to the archive's `Cargo.toml.orig`; the published archive's normalized
`Cargo.toml` and packaging metadata are not additional application code changes.

Native FFI remains inside this dependency. The consuming application crates
retain `unsafe_code = "forbid"`.

The proposed remote is `https://github.com/Matheus-TestUser1/winsafe.git`.
This work is prepared locally for review; no publication is implied by this URL.
