# A830（K90 annibale / SM8750）内核驱动接入笔记

分支：`k90/a830-kernel`，基线 `Adreno740@9bf9160`。决定见 NativeMetal fork `docs/k90/abi-decision.md`：在 Adreno740 内增加 A830 支持，保持服务名 `NativeAdreno` 与 `NativeAdrenoABI v2` 超集。

## 硬件事实来源（只作参照，不直接拷贝整驱动）

- K90 HackiOS 初始化 23 步：`k90-kernel@e46ed47:xnu/files/bsd/dev/adreno8/adreno8.c:1-35`（见 NativeMetal fork `docs/k90/hardware-facts.md`）。
- Pagani Adreno830（MIT，`IssacL04/UniXNU-Pagani-Drivers@c888efd:drivers/Adreno830/`）：
  - `A830Profile.h:6-12`：默认 `A830ProfileAnnibale`，序列/数值来自 K90 XNU 实测，13T 测量优先（上电、PLL、host rail/DDR votes、SCM init）。
  - `A830Regs.h:3,384-385,521`：chip id `0x44050001`（gen8-0-1，**2026-12-30 K90 真机 DT `qcom,chipid` 已确认**）、GMEM 12 MiB @ `0x04000000`、GMU chip id `0x08000100`（未读回）。真机 DT 另给：UBWC 5、min-access-length 32、reg 7 段、IRQ SPI 300/80、时钟 `gcc_gpu_memnoc_gfx/gpu_cc_ahb/apb_pclk`（详见 NativeMetal fork `docs/k90/device-verify-2026-12-30.md`）。
  - `A830HwInit.h`：由 KGSL/Linux/Mesa 寄存器表生成（文件头含来源 SHA-256 与差异说明）。

## 待做

1. 按 chip id 分流 A740 写死路径：`NativeAdrenoPublish.cpp`、`NativeAdrenoGmuConfig.cpp`、`NativeAdrenoPwrup.*`、`NativeAdrenoGpuContext.*`（tests 里 `0x43050a01` 断言同步扩 A830 用例）。
2. 以 `A830ProfileAnnibale` 数值为 A830 板级首版；`A830HwInit.h` 表并入时保留来源哈希。
3. A830 chip id 以 K90 真机读回为准（`0x44050000` vs `0x44050001`）。
