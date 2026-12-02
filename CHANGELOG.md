# Changelog

## 0.3.0

- Added separate `riscv` and `arm` feature families.
- `riscv` selects the Hazard3 async time and synchronization backend for RISC-V
  targets.
- `arm` selects the Embassy time and synchronization backend for ARM/Cortex-M
  targets.
- Made the backends mutually exclusive and added compile-time checks.
- Updated dependencies and documentation for the 0.3 release.
