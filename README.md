# ZRAM-IR + LZ4KDR (Galaxy A24)

Standalone, temproot-safe KernelSU module running **ZRAM-IR v1.4 + LZ4KDR v1.5** alongside **ZSTD** immediate recompression on the **Samsung Galaxy A24 (`SM-A245F`, MT6789, kernel `6.12.69`)**.

Built on `common-android16-6.12` while waiting for Samsung's Android 17 kernel source release.

## Why Side-by-Side (`zramir0`)?
Samsung's stock `zram.ko` registers a permanent `android_rvh_process_madvise_bypass` hook and `PPNandswapMsgTh` expects `zram0->table` to remain allocated. Running `zram_ir.ko` side-by-side keeps stock `zram0` loaded and un-reset, avoiding kernel panics while switching active swap to `/dev/block/zramir0`.

## Tested Results (`SM-A245F` / `A245FXXSEGZK2`)
After **10+ hours** of continuous daily use (zero crashes/panics):
- **Algorithms:** `lz4kdr` (primary) + `zstd` (recomp `#1`, `zram_recomp_immediate=1`)
- **Orig data:** 4,550.2 MB (~4.44 GB)
- **Compressed / RAM used:** 1,909.4 MB / 1,952.7 MB (~43.3 MB allocator overhead)
- **Compression ratio:** **2.38:1** raw / **2.33:1** effective
- **RAM saved:** **~2.54 GB (57.1%)**
- **Compacted pages:** 2,140,234

## Compatibility
- **Verified:** `SM-A245F` on `6.12.69-android16-6-abA245FXXSEGZK2-4k` (standalone, no other modules required).
- **Other A24 variants (`SM-A245M`, `SM-A245N`, or different builds):** Not yet tested; `insmod` will simply refuse to load if `vermagic` or symbol CRCs differ (won't brick).

## Install
1. Flash `zram_ir_a24_v0.1.2-beta.zip` in KernelSU Manager (or Magisk).
2. Do a **soft reboot** so the module registers cleanly.
3. Tap **Action** in KernelSU Manager to enable and check status. (Nothing runs automatically on boot.)

## Notes
- Don't resize or reset `zram0` while active (via kernel manager, Termux, `service.d`, or other modules).
- Other VM tweaks (`swappiness`, dirty ratio, I/O scheduler) still work normally.
- **Full reboot** reverts cleanly to stock `zram0`.
- Kernel managers like FKM can read `lz4kdr` via the module's global `sysfs` bind-mount; DevCheck may hide the compression label since it doesn't recognize `lz4kdr`.

## Credits
- Upstream **ZRAM-IR & LZ4KDR** by Masahito Suzuki ([firelzrd/zram-ir](https://github.com/firelzrd/zram-ir))
- License: GPL-2.0
