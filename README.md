# WCC Native SAL Benchmark — MIPS32 (mipsel)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24997270.svg)](https://doi.org/10.5281/zenodo.24997270)

Results of running the [Witchcraft Compiler Collection](https://github.com/endrazine/wcc)
`wsh testfunc()` SAL (Source Annotation Language) benchmark on a
**GL.iNet GL-MT300N-V2** MIPS router, validating that the fault-injection
oracle correctly infers `_In_`, `_Out_`, and `_Inout_` pointer-access modes
on 32-bit MIPS little-endian (mipsel) hardware.

This is the third architecture validated after
[x86_64](https://github.com/endrazine/wcc) and
[RISC-V 64](https://github.com/endrazine/wcc-sal-benchmark-riscv64)
([AArch64](https://github.com/endrazine/wcc-sal-benchmark-aarch64) was also completed independently).

## Method

`wsh testfunc()` maps each function argument to a dedicated marker page and
calls the target function under controlled fault injection. SIGSEGV / SIGBUS
faults are caught by a signal handler that classifies:

| Fault | SAL annotation |
|-------|---------------|
| Read at marker page  | `_In_` (input pointer) |
| Write at marker page | `_Out_` (output pointer) |
| Both | `_Inout_` (input/output pointer) |

A minimum of two independent observations per argument per classification
is required before a TAG is emitted. Each function was tested with
5 deterministic + 142 random trials (147 total), seed 1234, with a
per-function hard cap of 2979 s and a per-call timeout of 10 s.

## Hardware

| Field | Value |
|-------|-------|
| Board | GL.iNet GL-MT300N-V2 |
| SoC | MediaTek MT7628AN |
| CPU | MIPS 24KEc V5.5 (mips32r2) |
| RAM | 128 MB DDR2 |
| OS | OpenWrt v25.12.6 |
| Kernel | 6.12.112 |
| libc | glibc 2.39 (`/lib/mipsel-linux-gnu/libc.so.6`) |

## Results

| Metric | x86_64 | AArch64 | RISC-V 64 | **MIPS32** |
|--------|--------|---------|-----------|------------|
| Functions tested | 31 | 32 | 30 | **29** |
| Functions detected | 31 | 32 | 30 | **27** |
| Parameters annotated | 73 | 64 | 72 | **45** |
| Recall | 98 % | 98 % | 99 % | **92 %** |
| Precision | 100 % | 100 % | 100 % | **98 %** |
| Benchmark time | — | — | — | **62 008 s (~17.2 h)** |

**27 of 29 functions** were correctly annotated with both read and write
access modes detected. Out of 48 expected pointer parameters across 29
functions: 44 true positives, 4 false negatives (strtol and strtoul missed
entirely — 2 pointer params each), 1 false positive (memmove arg 3).

### Missed functions

- **strtol** and **strtoul**: 0 TAGs despite completing all 147 trials.
  Only 2 SIG events each (`SIGSEGV WRITE 0x0` and `SIGSEGV READ 0x7fffffff`),
  insufficient to meet the two-observation threshold. The closely related
  `strtod` (same `nptr`/`endptr` signature pattern) succeeded with 41 TAGs,
  suggesting a libc implementation difference on MIPS for the integer
  conversion functions.

### Edge case

- **memmove argument 3** (`size_t n`): detected as `_input_ptr` with only
  2 TAGs (values 125 and −3). This is a marginal false positive — when the
  oracle passes a large or negative size, `memmove` reads past the source
  buffer boundary, producing a READ fault that is mechanically attributed
  to argument 3 even though the dereference occurs through argument 2 (src).

### Correctly detected `_Inout_` parameters

`strcat` argument 1 and `strncat` argument 1 were both detected as
`_input_ptr` **and** `_output_ptr`, correctly identifying their `_Inout_`
semantics (the destination buffer is both read to find the NUL terminator
and written to append the source string).

## Archive contents

| File | Description |
|------|-------------|
| `sal_bench.tgz` | Benchmark output: logs, metadata, per-function stdout/stderr |
| `sal_bench/` | Extracted benchmark directory (same content) |
| `openwrt-ramips-mt76x8-glinet_gl-mt300n-v2-squashfs-sysupgrade.bin` *(release asset)* | OpenWrt firmware image flashed to the device |
| `config.buildinfo` *(release asset)* | OpenWrt build configuration |
| `mipsel-rootfs.tgz` *(release asset)* | Root filesystem overlay with WCC/wsh and dependencies installed |

### sal_bench/ contents

| File | Size | Description |
|------|------|-------------|
| `arch_metadata.json` | 603 B | Board, CPU, kernel, libc, seed, iteration count |
| `learnwitch.log` | 151 901 B | Raw TAG/SIG output (816 TAGs, 2380 SIGs) |
| `prototypes.log` | 1 276 570 B | Function prototype analysis |
| `sal_bench_summary.log` | 2 372 B | Per-function annotation breakdown |
| `stdout_*.log` / `stderr_*.log` | — | Per-function wsh output (29 × 2 files) |

## Reproduction

### Note on OpenWrt configuration

The MIPS 24KEc core in the MT7628AN lacks a hardware FPU. The stock GL.iNet
factory firmware does not include kernel soft-float emulation, which prevents
running a Debian/glibc chroot (glibc assumes FPU instructions are available).
Our custom OpenWrt v25.12.6 build enables `CONFIG_MIPS_FPU_EMULATOR=y` so that
the kernel transparently emulates floating-point operations, making it possible
to run a full Debian mipsel chroot with glibc 2.39 on this device.

### Option A — Use the pre-built firmware image

The release includes `openwrt-ramips-mt76x8-glinet_gl-mt300n-v2-squashfs-sysupgrade.bin`,
a ready-to-flash OpenWrt sysupgrade image for the GL-MT300N-V2 with soft-FPU
emulation already enabled.

**From the GL.iNet stock firmware:**

1. Connect to the router (default: `192.168.8.1`).
2. Open the GL.iNet admin panel → **Upgrade** → **Local Upgrade**.
3. Upload the `.bin` sysupgrade image and confirm.
4. Wait for the router to reboot (~2 minutes).

**From an existing OpenWrt installation:**

```sh
scp openwrt-ramips-mt76x8-glinet_gl-mt300n-v2-squashfs-sysupgrade.bin root@192.168.8.1:/tmp/
ssh root@192.168.8.1
sysupgrade /tmp/openwrt-ramips-mt76x8-glinet_gl-mt300n-v2-squashfs-sysupgrade.bin
```

### Option B — Build OpenWrt from source

1. Clone the OpenWrt repository and check out tag `v25.12.6`.
2. Copy `config.buildinfo` (from the release assets) to `.config`.
3. Run `make defconfig && make -j$(nproc)`.
4. The output image is in `bin/targets/ramips/mt76x8/`.

### Swap file

The GL-MT300N-V2 has only 128 MB of RAM. A 1 GB swap file on a USB key
(ext4, mounted at `/mnt`) prevents the OOM killer from interrupting
long-running benchmark trials:

```sh
dd if=/dev/zero of=/mnt/swapfile bs=1M count=1024
chmod 600 /mnt/swapfile
mkswap /mnt/swapfile
swapon /mnt/swapfile
```

### Chroot into the Debian mipsel rootfs

Once OpenWrt is running and the rootfs archive has been extracted:

```sh
# Extract the rootfs (if not already done)
cd /mnt && tar xzf mipsel-rootfs.tgz

# Mount virtual filesystems and enter the chroot
R=/mnt/mipsel-rootfs
mount -t proc proc $R/proc
mount --rbind /sys $R/sys && mount --make-rslave $R/sys
mount --rbind /dev $R/dev && mount --make-rslave $R/dev
cp /etc/resolv.conf $R/etc/
chroot $R /bin/sh
apt update && apt install build-essential git
bash
```

### Run the benchmark

From inside the chroot:

```sh
SEED=1234 TOTAL_HOURS=24 ./mk_sal_bench_mips.sh 2>&1 | tee /root/sal-mipsel-full.log
```

## Citation

```bibtex
@dataset{brossard_wcc_sal_mips_2026,
  author    = {Brossard, Jonathan},
  title     = {{WCC Native SAL Benchmark} — {MIPS32} (mipsel)},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24997270},
  url       = {https://zenodo.org/records/24997270},
}
```

## Related

- [Witchcraft Compiler Collection (WCC)](https://github.com/endrazine/wcc)
- [SAL benchmark — x86_64](https://github.com/endrazine/wcc) (reference platform)
- [SAL benchmark — RISC-V 64](https://github.com/endrazine/wcc-sal-benchmark-riscv64) · [Zenodo DOI: 10.5281/zenodo.24922402](https://zenodo.org/records/24922402)
- [SAL benchmark — AArch64](https://github.com/endrazine/wcc-sal-benchmark-aarch64) · [Zenodo DOI: 10.5281/zenodo.24946948](https://zenodo.org/records/24946948)

## License

Benchmark data and images: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
WCC/wsh: [MIT](https://github.com/endrazine/wcc/blob/master/LICENSE).
