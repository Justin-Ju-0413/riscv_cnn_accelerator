# A RISC-V CNN accelerator for Hummingbird E203

[中文](README.md) · English

This final-year project (FYP) connects a Hummingbird E203 processor (RV32IMAC) to a 4×4 processing-element array through NICE custom instructions. The array uses output-stationary dataflow with INT8 weights and activations and INT32 accumulation. On Linux, a mock CPU lets you check the NICE request/response handshake and the convolution results.

## Reproduce the FYP RTL baseline

Open Bash on Ubuntu or Ubuntu on WSL2 and start in an empty directory. Install `git`, `make`, `iverilog` (includes `vvp`) and `diffutils` (includes `cmp`). The commands below check out the **same release tag** in the accelerator and companion SoC repositories, compare their NICE core RTL and run the module-level testbench.

```bash
set -euo pipefail
tag=env-baseline-2026-07-27
git clone --depth 1 --branch "$tag" https://github.com/Justin-Ju-0413/riscv_cnn_accelerator.git accelerator
git clone --depth 1 --branch "$tag" https://github.com/Justin-Ju-0413/e203_hbirdv2.git soc
cmp accelerator/hw/rtl/acc/cnn_nice_core.v soc/rtl/e203/subsys/cnn_nice_core.v
make -C accelerator/hw/sim run | tee rtl.log
grep -F '[TB_PASS] mock NICE regression completed' rtl.log
```

`cmp` succeeds silently. The testbench prints `[TB_PASS] mock NICE regression completed` when the checks pass. If a build or check fails, inspect the terminal output and `rtl.log` in the current directory. Compare `git -C accelerator rev-parse HEAD` and `git -C soc rev-parse HEAD` with the commits below. [Baseline testbench](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/d196cb8f064743bc876de3027b50ca40f66e4931/hw/tb/tb_cpu_mock.v)

## Reproducible release pairs

| Tag shared by both repositories | Accelerator | Companion SoC |
|---|---|---|
| `env-baseline-2026-07-27` | [FYP baseline release](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/releases/tag/env-baseline-2026-07-27) · [`d196cb8`](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/tree/d196cb8f064743bc876de3027b50ca40f66e4931) | [SoC release](https://github.com/Justin-Ju-0413/e203_hbirdv2/releases/tag/env-baseline-2026-07-27) · [`b32f09e`](https://github.com/Justin-Ju-0413/e203_hbirdv2/tree/b32f09ef70935915a0ef9ac5ba92f347067200a3) |
| `mphil-nice-v2-poc-v0.1.0` | [NICE v2 prototype release](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/releases/tag/mphil-nice-v2-poc-v0.1.0) · [`80c5c61`](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/tree/80c5c6136f730b426e008a42efcc415ea73cf466) | [SoC release](https://github.com/Justin-Ju-0413/e203_hbirdv2/releases/tag/mphil-nice-v2-poc-v0.1.0) · [`f633475`](https://github.com/Justin-Ju-0413/e203_hbirdv2/tree/f6334755dd33b37b76c391f50fbae1d4e7d62b87) |

The NICE v2 prototype tests a standalone memory path. `CAP` reports capabilities, `MLOAD` loads one aligned word into one of two 16-word scratchpad banks, and `MSTAT` reads it back. Sixteen directed checks cover handshaking under backpressure, errors, timeouts and reset. Repeat the first command block in another empty directory with `tag` set to `mphil-nice-v2-poc-v0.1.0`, then run the following checks. [Interface specification](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/80c5c6136f730b426e008a42efcc415ea73cf466/docs/roadmap/NICE_V2_ABI_AND_ICB_POC.md) · [Prototype testbench](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/80c5c6136f730b426e008a42efcc415ea73cf466/hw/tb/tb_nice_v2_memory.v)

```bash
make -C accelerator/hw/sim run_v2 | tee nice-v2.log
grep -F '[NICE_V2_PASS] 16 directed memory-path checks passed' nice-v2.log
```

## Results and scope

- **Full-SoC simulation.** The historical software-driven minimal CNN v1 case expects `RSTAT=19`. An earlier dot-product case returned `RSTAT=320`. Reproducing the full-SoC regression also requires the matching SoC, a patched Nuclei SDK application and a RISC-V toolchain. [Baseline record](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/d196cb8f064743bc876de3027b50ca40f66e4931/docs/CURRENT_STATE.md) · [Full-SoC regression](scripts/run_sdk_fullsoc_regression.sh)
- **Kernel cycles and board demonstration.** The recorded 5.282× speedup is for one 3×3 convolution kernel, which took 1,516 cycles on the CPU and 287 on the accelerator. The historical FPGA demonstration passed all ten selected samples. Each new board result requires its own board identification, bitstream and observations. [Historical results and scope](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/80c5c6136f730b426e008a42efcc415ea73cf466/docs/showcase/README.md)
- **Research proposal.** The NICE v2 release covers the single-word load and readback above. The November 2026 data-movement proposal identifies tiled GEMM, one convolution case and a short selective-scan block as research targets, each requiring an implementation and measurements. [Research proposal](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/de2372e9f3db27d6a0df4d10966c98b24e57fb1a/docs/roadmap/MPHIL_TENSOR_SSM_RESEARCH_PLAN_2026.md)

## Source and engineering documents

- **Implementation.** The numerical reference is in [algo/](algo/), RTL and testbenches in [hw/](hw/), firmware and software interfaces in [sw/](sw/), and integration patches in [patches/](patches/). [E203/NICE integration](docs/E203_FORMAL_INTEGRATION.md)
- **Running and recovery.** The project script supports `gen_model`, `run_hw` and `precheck`. For a full-SoC or board setup, see the recovery instructions, pre-board regression, board preparation and Vivado handoff. [Project script](Project_Manager.sh) · [Recovery](docs/PHASE4_RECOVERY.md) · [Pre-board regression](scripts/run_preboard_verification.sh) · [Board preparation](docs/PHASE5_BOARD_PREP.md) · [Vivado handoff](docs/VIVADO_FPGA_HANDOFF.md)
- **Delivery and history.** [Document index](docs/PROJECT_INDEX.md) · [Project status](docs/CURRENT_STATE.md) · [Delivery summary](docs/SUMMARY.md) · [History by phase](docs/PHASE_HISTORY.md) · [Progress log](docs/PROGRESS.md) · [Historical quick start](docs/QUICKSTART.md)
- **Branches and releases.** The FYP is complete. Both repositories maintain documentation, CI and release navigation on `main`. The accelerator branch `codex/a7-bringup-v2-main` and its SoC counterpart `codex/a7-bringup-v2-soc` preserve the A7 engineering snapshot. For engineering changes, record both commits, the tool versions and the success markers. For releases, check the SoC workflow’s `paired-releases` result. [Branch policy](docs/BRANCH_STRATEGY.md) · [Project collaboration rules](docs/PROJECT_RULES.md) · [Accelerator CI](.github/workflows/research-ci.yml) · [Paired CI run](https://github.com/Justin-Ju-0413/e203_hbirdv2/actions/runs/31516874624)

## License

[Apache License 2.0](LICENSE)
