# bobbuild

**BDK category library — build systems / packaging.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Build systems and packaging tools — the assembly toolchain shelf, not a runtime library.

## Reference submodules (5)

| Path | Source | Pin |
|---|---|---|
| libs/cmake | https://github.com/Kitware/CMake.git | ba97dfa88d6d57b4c7ab6f0e0e29bed41100225d |
| libs/conan | https://github.com/conan-io/conan.git | d1e8d5fe5453080db4fe36d3af9654e9cad1a087 |
| libs/meson | https://github.com/mesonbuild/meson.git | ad5d82af22d85c6de921fce816e5c114a3b5a19e |
| libs/ninja | https://github.com/ninja-build/ninja.git | 936d322f8da93e9fa3a9988f89c124044bac5521 |
| libs/vcpkg | https://github.com/microsoft/vcpkg.git | 97085b00efdb109e522b6a19ee6261358b3a7b31 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
