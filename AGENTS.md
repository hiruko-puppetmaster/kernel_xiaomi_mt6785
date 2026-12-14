# AGENTS.md — begonia 4.14 kernel guardrails

This repository builds a **non-GKI Linux 4.14 OpenELA** kernel for the Xiaomi
Redmi Note 8 Pro. Read this file before touching any kernel source, config,
workflow, or packaging script.

## Target

- Device: Xiaomi Redmi Note 8 Pro, codenames `begonia` / `begoniain`, SoC MediaTek MT6785.
- A-only device: `is_slot_device=0`, boot partition `/dev/block/by-name/boot`.
- OS target: Android 16 (API 36) with Dynamic Partitions.
- Packaging: AnyKernel3 flashable zip containing `Image.gz-dtb`; **zero external
  vendor `.ko` modules**.

## Kernel base

- Non-GKI Linux 4.14 OpenELA (`VERSION=4`, `PATCHLEVEL=14`, `EXTRAVERSION=-openela`).
- Defconfig: `arch/arm64/configs/begonia_user_defconfig`.
- Never run GKI KMI/ABI parity checks. This is not GKI and this build has no
  external modules.

## Hard brick-avoidance guardrails (non-negotiable)

- NEVER target Linux 4.19 (`kernel_xiaomi_mt6785_4.19`).
- ALWAYS build and package `Image.gz-dtb` in AnyKernel3. NEVER package a bare
  `Image.gz`.
- NEVER include or flash `dtbo.img`, `vbmeta`, `lk`, or `preloader`.
- NEVER enable `CONFIG_ARM64_LSE_ATOMICS` (MT6785 4.14 instability).
- NEVER integrate KernelPatch / APatch (KPM) on MT6785 4.14.
- NEVER edit `arch/arm64/configs/begonia_user_defconfig` directly. Put every
  tweak in `arch/arm64/configs/perf.fragment` and merge it with
  `scripts/kconfig/merge_config.sh`.

## Mandatory Android 16 + Dynamic Partition baseline

The built `.config` must contain all of the following:

```text
CONFIG_BLK_DEV_DM=y
CONFIG_DM_VERITY=y
CONFIG_EROFS_FS=y
CONFIG_EROFS_FS_ZIP=y
CONFIG_F2FS_FS=y
CONFIG_PSI=y
CONFIG_BPF=y
CONFIG_BPF_SYSCALL=y
CONFIG_CGROUP_BPF=y
CONFIG_ENERGY_MODEL=y
CONFIG_CPU_FREQ_GOV_SCHEDUTIL=y
CONFIG_CPU_FREQ_DEFAULT_GOV_SCHEDUTIL=y
CONFIG_PSTORE=y
CONFIG_PSTORE_RAM=y
```

Tree-specific verification notes (verified against this repository's Kconfig
files; see `audit.md`):

- `CONFIG_ENERGY_MODEL` is **not defined** anywhere in this 4.14 tree. The
  tree's MTK EAS equivalent is `CONFIG_SCHED_TUNE=y` plus
  `CONFIG_DEFAULT_USE_ENERGY_AWARE=y`; the build gate checks those instead.
- `CONFIG_DM_LINEAR` has no Kconfig symbol in 4.14. `dm-linear` is always
  linked into `dm-mod` when `CONFIG_BLK_DEV_DM=y`
  (`drivers/md/Makefile`: `dm-mod-y += ... dm-linear.o`).

## Performance baseline

Keep schedutil + EAS + MTK FPSGO intact. `perf.fragment` sets the verified
options for:

- `CONFIG_CC_OPTIMIZE_FOR_PERFORMANCE=y`, `CONFIG_HZ_300=y`, `CONFIG_PREEMPT=y`
- `CONFIG_UCLAMP_TASK=y`, `CONFIG_UCLAMP_TASK_GROUP=y`
- `CONFIG_ZRAM=y`, `CONFIG_ZRAM_WRITEBACK=y`, `CONFIG_CRYPTO_LZ4=y`,
  `CONFIG_CRYPTO_ZSTD=y`
- `CONFIG_MQ_IOSCHED_DEADLINE=y`, `CONFIG_MQ_IOSCHED_KYBER=y`
- `CONFIG_TCP_CONG_BBR=y`, `CONFIG_DEFAULT_BBR=y`
- `CONFIG_NET_SCH_FQ=y`, `CONFIG_NET_SCH_FQ_CODEL=y`

Strip heavy debug bloat (`CONFIG_SCHED_DEBUG`, `CONFIG_KASAN`,
`CONFIG_UBSAN`) while keeping `CONFIG_PSTORE_RAM=y` and `CONFIG_FTRACE=y`.
FTRACE must stay enabled: it selects `CONFIG_TRACING`, which declares the
`event_trace_printk()` helpers used by the MTK CMDQ mailbox driver. Leave
`CONFIG_FUNCTION_TRACER` unset.

## Build rules

- Offload every build to GitHub Actions (`.github/workflows/build.yml`,
  `ubuntu-24.04`). Do not run a full kernel compilation locally.
- Toolchain: AOSP Clang 18 `r522817` (fallback Clang 17 `r498229b` only if the
  18 prebuilt is unavailable), with
  `LLVM=1 LLVM_IAS=1 HOSTCFLAGS="-fcommon" KCFLAGS="-Wno-error"`.
- LTO: ThinLTO only — `CONFIG_LTO_CLANG=y` plus `CONFIG_THINLTO=y`. NEVER use
  Full LTO (`CONFIG_THINLTO` unset). This tree has no
  `CONFIG_LTO_CLANG_THIN` symbol. `# CONFIG_MODVERSIONS is not set` is a
  mandatory ThinLTO guardrail: MODVERSIONS emits 32-bit absolute `__crc_*`
  entries and `ld.lld` rejects the resulting `R_AARCH64_ABS32` relocations.
  The build ships no external `.ko` modules, so CRC versioning is unnecessary.
  The MTK vendor `ANDROID_DEFAULT_SETTING` previously did `select MODVERSIONS`;
  that single select was removed from
  `drivers/misc/mediatek/Kconfig.default` so the fragment guardrail can take
  effect. `lto_lds()` in `scripts/link-vmlinux.sh` must use this tree's thin
  archive name `built-in.o` (not `built-in.a`).
- Package `Image.gz-dtb` (never bare `Image.gz`) in AnyKernel3. The zip must
  contain `anykernel.sh` and `Image.gz-dtb` at its root and must contain no
  `dtbo.img`.
- Use `is_slot_device=0`, `block=/dev/block/by-name/boot`, and
  `ramdisk_compression=auto` semantics in `anykernel.sh` (current AnyKernel3
  spells these `IS_SLOT_DEVICE`, `BLOCK`, `RAMDISK_COMPRESSION`).
- Never run `adb`, never flash, never push without explicit human approval.

## Audit rule

Never claim success without running the real verification command and reading
its exit code. Append the raw, unedited command output to **both**:

- `~/begonia-kernel/audit.md`
- `/sdcard/Download/deepseek-audit.md`

`audit.md` is git-ignored and must never be committed. Stop before `git push`
or flashing and wait for explicit approval.
