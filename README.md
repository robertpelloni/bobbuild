# bobbuild

**bobbuild — the build systems / packaging category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/cmake | Kitware/CMake | ba97dfa88d6d57b4c7ab6f0e0e29bed41100225d |
| libs/meson | mesonbuild/meson | ad5d82af22d85c6de921fce816e5c114a3b5a19e |
| libs/ninja | ninja-build/ninja | 936d322f8da93e9fa3a9988f89c124044bac5521 |
| libs/conan | conan-io/conan | d1e8d5fe5453080db4fe36d3af9654e9cad1a087 |
| libs/vcpkg | microsoft/vcpkg | 97085b00efdb109e522b6a19ee6261358b3a7b31 |
