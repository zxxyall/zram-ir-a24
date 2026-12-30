# ZRAM-IR + LZ4KDR (Galaxy A24) — Dual-Algorithm ZRAM

Standalone KernelSU module running **two compression algorithms at once** — **LZ4KDR v1.5** (primary) and **ZSTD** (immediate recompression via **ZRAM-IR v1.4**) — on the **Samsung Galaxy A24 (`SM-A245F`, MT6789, kernel `6.12.69`)**.

Built on `common-android16-6.12` while waiting for Samsung's Android 17 kernel source release.

## Why Side-by-Side (`zramir0`)?
Samsung's stock `zram.ko` registers a permanent `android_rvh_process_madvise_bypass` hook and `PPNandswapMsgTh` expects `zram0->table` to remain allocated. Running `zram_ir.ko` side-by-side keeps stock `zram0` loaded and un-reset, avoiding kernel panics while switching active swap to `/dev/block/zramir0`.

## Stock Linux 6.12 LZ4 vs LZ4KDR v1.5 + ZSTD
Based on the upstream [LZ4KDR v1.5 performance comparison](https://firelzrd.github.io/zram-ir/lz4kdr-performance.html) (AMD Ryzen 7 7840HS userspace benchmark; Linux 6.12 LZ4 uses LZ4 1.7.3 encode / 1.8.3 decode):

| Metric | Stock Linux 6.12 LZ4 | LZ4KDR v1.5 |
| --- | --- | --- |
| Encode speed | Baseline | **+21.9% faster** |
| Decode speed | Baseline | **+20.1% faster** |
| Compressed size | Baseline | **+1.6% larger** (avg) |

To offset LZ4KDR's slightly larger output while keeping its speed, this module pairs **`lz4kdr` (primary)** with **`zstd` (immediate recompression, `zram_recomp_immediate=1`)** via **ZRAM-IR**.

> Upstream benchmarks were measured in userspace (not yet in a running kernel's zram). Actual compression ratio and RAM savings will vary per device, apps, and workload.

## Compatibility
- **Tested on:** `SM-A245F` with KernelSU **temproot** on `6.12.69-android16-6-abA245FXXSEGZK2-4k` (standalone, no other modules required).
- **Other A24 variants (`SM-A245M`, `SM-A245N`, or different builds):** Not yet tested; `insmod` will simply refuse to load if `vermagic` or symbol CRCs differ (won't brick).

## Install
1. Download `zram_ir_a24_v0.1.2-beta.zip` from [Releases](https://github.com/zxxyall/zram-ir-a24/releases) and flash it in **KernelSU Manager**.
2. Flash `zram_ir_a24_v0.1.2-beta.zip` in **KernelSU Manager**.
3. Do a **soft reboot** so the module registers cleanly.
4. Tap **Action** in KernelSU Manager to enable. (Nothing runs automatically on boot.)

## Quick Check (Termux / Terminal)
Run this to verify both compression algorithms are active:

```sh
su -c '
echo "Primary : $(cat /sys/block/zramir0/comp_algorithm)"
echo "Recomp  : $(cat /sys/block/zramir0/recomp_algorithm)"
echo "Immed   : $(cat /sys/module/zram_ir/parameters/zram_recomp_immediate)"
'
```

## Notes
- Don't resize or reset `zram0` while active (via kernel manager, Termux, `service.d`, or other modules).
- Other VM tweaks (`swappiness`, dirty ratio, I/O scheduler) still work normally.
- **Full reboot** reverts cleanly to stock `zram0`.
- Kernel managers like FKM can read `lz4kdr` via the module's global `sysfs` bind-mount; DevCheck may hide the compression label since it doesn't recognize `lz4kdr`.

## Credits
- Upstream **ZRAM-IR & LZ4KDR** by Masahito Suzuki ([firelzrd/zram-ir](https://github.com/firelzrd/zram-ir))
- License: GPL-2.0
