# Non-KSU build changes

Adapted from ceigt/astonc-kernel-build at main (baseline workflow).

## Changed files

- `sources.lock.json`
  - `kernel.url`: AlphaDroid official sm8550 kernel repo
  - `kernel.commit`: `5c64d51d1fc59e7f2827af3274f190fd976f1dae`
    (AlphaDroid `alpha-16.2` non-KSU branch head; no `KernelSU-Next` submodule)
  - removed the `kernelsu` block
- `scripts/fetch.sh`
  - no longer reads `kernelsu` from the lock file
  - no longer clones `KernelSU-Next`
  - aborts if the kernel tree unexpectedly contains a `KernelSU-Next` gitlink
- `scripts/build.sh`
  - strips `CONFIG_KSU` / `# CONFIG_KSU_*` lines from the copied baseline config
  - writes `.scmversion` = `-ga62400d531bc` so the kernel release string stays
    `5.15.197-ga62400d531bc` and vendor module vermagic still matches the ROM
- `scripts/verify-config.py`
  - allows removal of `CONFIG_KSU*` symbols (non-KSU build)
  - requires no `CONFIG_KSU*` symbol to be set to `y`
  - still requires ARM64, Full LTO, CFI, MODVERSIONS, module signing/protection

## Not changed

- `configs/astonc-baseline.config` (its SHA-256 still matches the lock file)
- `modules`, `devicetrees` commits and the AOSP Clang r563880c toolchain
- the `baseline` kernel release/timestamp fields in the lock file
- `.github/workflows/baseline.yml` (Actions -> "astonc baseline kernel")

## Expected artifact

Artifact `astonc-baseline-validation-<run>`; `compile-status.txt` = `success`;
`Image.experimental` = raw non-KSU ARM64 kernel Image (NOT a flashable boot.img).

A compile success only proves the build completed. Bootability, vendor module
compatibility and APatch compatibility are NOT verified by the workflow.
