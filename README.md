<a name="lightweight-cnn-accelerator-for-risc-v-hummingbird-e203"></a>

# Hummingbird E203 的 RISC-V CNN 加速器

中文 · [English](README.en.md)

<a name="key-features--关键规格"></a>

这套本科毕设通过 NICE 自定义指令，把 Hummingbird E203（RV32IMAC）连接到 4×4 处理单元阵列。阵列采用输出驻留数据流，接收 INT8 权重与激活值，使用 INT32 累加。读者可在 Linux 上用模拟 CPU 检查 NICE 请求与响应握手，以及卷积运算结果。

<a name="quick-start--快速开始"></a>

## 复现毕设 RTL 基线

在 Ubuntu 或 WSL2 的 Ubuntu 中打开 Bash，从一个空目录开始。需要 `git`、`make`、`iverilog`（含 `vvp`）和 `diffutils`（含 `cmp`）。以下命令取出**同一发布标签**的加速器和配套 SoC，比较两份 NICE 核心 RTL，然后运行模块级测试台。

```bash
set -euo pipefail
tag=env-baseline-2026-07-27
git clone --depth 1 --branch "$tag" https://github.com/Justin-Ju-0413/riscv_cnn_accelerator.git accelerator
git clone --depth 1 --branch "$tag" https://github.com/Justin-Ju-0413/e203_hbirdv2.git soc
cmp accelerator/hw/rtl/acc/cnn_nice_core.v soc/rtl/e203/subsys/cnn_nice_core.v
make -C accelerator/hw/sim run | tee rtl.log
grep -F '[TB_PASS] mock NICE regression completed' rtl.log
```

`cmp` 成功时没有输出。测试台通过后会打印 `[TB_PASS] mock NICE regression completed`。若编译或检查失败，查看终端和当前目录的 `rtl.log`，再用 `git -C accelerator rev-parse HEAD` 与 `git -C soc rev-parse HEAD` 对照下表。[基线测试台](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/d196cb8f064743bc876de3027b50ca40f66e4931/hw/tb/tb_cpu_mock.v)

<a name="repository-entry--仓库入口"></a>

## 两组可复现的发布版本

| 同名标签 | 加速器 | 配套 SoC |
|---|---|---|
| `env-baseline-2026-07-27` | [毕设基线发布](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/releases/tag/env-baseline-2026-07-27) · [`d196cb8`](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/tree/d196cb8f064743bc876de3027b50ca40f66e4931) | [SoC 发布](https://github.com/Justin-Ju-0413/e203_hbirdv2/releases/tag/env-baseline-2026-07-27) · [`b32f09e`](https://github.com/Justin-Ju-0413/e203_hbirdv2/tree/b32f09ef70935915a0ef9ac5ba92f347067200a3) |
| `mphil-nice-v2-poc-v0.1.0` | [NICE v2 原型发布](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/releases/tag/mphil-nice-v2-poc-v0.1.0) · [`80c5c61`](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/tree/80c5c6136f730b426e008a42efcc415ea73cf466) | [SoC 发布](https://github.com/Justin-Ju-0413/e203_hbirdv2/releases/tag/mphil-nice-v2-poc-v0.1.0) · [`f633475`](https://github.com/Justin-Ju-0413/e203_hbirdv2/tree/f6334755dd33b37b76c391f50fbae1d4e7d62b87) |

NICE v2 原型验证独立的内存通路。`CAP` 查询能力，`MLOAD` 从对齐地址读一个字到两个各含 16 个字的暂存区之一，`MSTAT` 读回。16 项定向检查涵盖握手等待、错误、超时及复位。在另一个空目录重跑上面的命令，将 `tag` 改为 `mphil-nice-v2-poc-v0.1.0`，然后运行下面的检查。[接口定义](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/80c5c6136f730b426e008a42efcc415ea73cf466/docs/roadmap/NICE_V2_ABI_AND_ICB_POC.md) · [原型测试台](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/80c5c6136f730b426e008a42efcc415ea73cf466/hw/tb/tb_nice_v2_memory.v)

```bash
make -C accelerator/hw/sim run_v2 | tee nice-v2.log
grep -F '[NICE_V2_PASS] 16 directed memory-path checks passed' nice-v2.log
```

<a name="verification--evidence--验证与证据"></a>

## 实验结果与适用范围

- **全 SoC 仿真。** 历史软件驱动的最小 CNN v1 用例期望 `RSTAT=19`，更早的点积用例得到 `RSTAT=320`。全 SoC 回归另需配套的 SoC、打好相应补丁的 Nuclei SDK 应用及 RISC-V 工具链。[基线记录](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/d196cb8f064743bc876de3027b50ca40f66e4931/docs/CURRENT_STATE.md) · [全 SoC 回归脚本](scripts/run_sdk_fullsoc_regression.sh)
- **内核周期与板上演示。** 已记录的 5.282 倍加速来自一个 3×3 卷积核，CPU 与加速器分别耗费 1,516 和 287 个周期。历史 FPGA 演示在 10 个选定样本上通过 10 个。新板测需说明板卡、比特流和实际观测。[历史指标与范围](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/80c5c6136f730b426e008a42efcc415ea73cf466/docs/showcase/README.md)
- **后续研究。** NICE v2 标签的实验范围是上述单字加载与读回。2026 年 11 月的数据搬运协处理器提案讨论了分块 GEMM、一个卷积用例和短 selective scan，这些设计需另行实现和测量。[研究提案](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/de2372e9f3db27d6a0df4d10966c98b24e57fb1a/docs/roadmap/MPHIL_TENSOR_SSM_RESEARCH_PLAN_2026.md)

<a name="project-structure--项目结构"></a>
<a name="documentation-guide--文档导航"></a>

## 源码与工程文档

- **实现。** 数值参考在 [algo/](algo/)，加速器 RTL 和测试台在 [hw/](hw/)，固件与软件接口在 [sw/](sw/)，配套补丁在 [patches/](patches/)。[E203/NICE 集成说明](docs/E203_FORMAL_INTEGRATION.md)
- **运行与恢复。** 工程入口支持 `gen_model`、`run_hw` 和 `precheck`。准备全 SoC 或上板环境时，可继续查恢复流程、预检查脚本、板卡准备及 Vivado 交接说明。[工程脚本](Project_Manager.sh) · [恢复流程](docs/PHASE4_RECOVERY.md) · [上板前回归](scripts/run_preboard_verification.sh) · [板卡准备](docs/PHASE5_BOARD_PREP.md) · [Vivado 交接](docs/VIVADO_FPGA_HANDOFF.md)
- **交付与历史。** [文档索引](docs/PROJECT_INDEX.md) · [项目状态](docs/CURRENT_STATE.md) · [交付摘要](docs/SUMMARY.md) · [阶段历史](docs/PHASE_HISTORY.md) · [进展日志](docs/PROGRESS.md) · [早期快速开始](docs/QUICKSTART.md)
- **分支与发布。** 毕设已结题，两仓的 `main` 维护文档、CI 和发布导航。`codex/a7-bringup-v2-main` 与 SoC 的 `codex/a7-bringup-v2-soc` 保留作 A7 工程快照。审阅工程变更时记录两仓提交、工具版本和成功标记，发布时核对配套 SoC 的 `paired-releases` 检查。[分支策略](docs/BRANCH_STRATEGY.md) · [项目协作规则](docs/PROJECT_RULES.md) · [本仓 CI](.github/workflows/research-ci.yml) · [配对 CI 运行](https://github.com/Justin-Ju-0413/e203_hbirdv2/actions/runs/31516874624)

<a name="license"></a>

## 许可证

[Apache License 2.0](LICENSE)
