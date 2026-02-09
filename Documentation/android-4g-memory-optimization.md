<!-- Started by Cursor ubuntu 20260209060236929 -->
# Android 4GB Memory Optimization (Kernel/Driver/Swap)

This note targets a 4GB-RAM Android device on a 4.14 kernel tree and
summarizes kernel-level knobs, driver memory practices, swap/compression
techniques, and open-source features that can be enabled and verified.

## 1) Kernel-level memory optimization plan

### 1.1 Enable core memory control and reclaim features
- Enable memory cgroup and swap accounting:
  - CONFIG_CGROUPS
  - CONFIG_MEMCG
  - CONFIG_MEMCG_SWAP
- Enable in-kernel low memory controls:
  - CONFIG_ANDROID_LOW_MEMORY_KILLER (drivers/staging/android/lowmemorykiller.c)
  - Tune LMK "minfree" and "adj" via sysfs to match app priority tiers.
- Enable process reclaim (already present in this tree):
  - CONFIG_PROCESS_RECLAIM (mm/process_reclaim.c)
  - Turn on at runtime: /sys/module/process_reclaim/parameters/enable_process_reclaim
- Enable reclaim pressure feedback:
  - CONFIG_VM_PRESSURE (mm/vmpressure.c)
  - Use vmpressure for userspace LMKD if needed.

### 1.2 Reduce fragmentation and right-size reserved memory
- Enable CMA and keep carveouts tight:
  - CONFIG_CMA, CONFIG_CMA_DEBUGFS
  - Use device tree or bootargs to avoid over-reserving CMA pools.
- Prefer IOMMU/scatter-gather where available to reduce CMA pressure.
- Use kvmalloc/vmalloc for large allocations to avoid high-order
  kmalloc failures and fragmentation.

### 1.3 Tune reclaim behavior (sysctl)
Suggested starting points, then tune with real workload traces:
- vm.swappiness = 80..120 (if swap/zram enabled)
- vm.vfs_cache_pressure = 100..200 (higher frees inode/dentry earlier)
- vm.min_free_kbytes: increase moderately to protect alloc latency
- vm.watermark_scale_factor: reduce if reclaim thrashes
- vm.page-cluster = 0..3 (lower can reduce swap bursts on slow storage)

### 1.4 Optional memory de-dup and huge page policy
- KSM (mm/ksm.c) can save RAM on identical pages but costs CPU.
  Enable only if workloads show strong gains.
- Transparent hugepage:
  - For 4GB devices, prefer "madvise" to avoid wasting memory
    on rarely-used large pages.

## 2) Driver memory optimization guidelines

### 2.1 Allocation and lifetime
- Avoid large static buffers in drivers; allocate on-demand and free
  as early as possible.
- Use kmem_cache for frequently allocated objects to reduce overhead
  and fragmentation.
- Use devm_* allocations for auto cleanup to prevent leaks.
- Prefer kvmalloc/kvzalloc for large buffers rather than high-order
  kmalloc to reduce OOM risk.

### 2.2 DMA and shared buffers
- Use dma_pool for many small DMA objects.
- Use dma-buf to share buffers across camera/display/codec drivers
  to avoid unnecessary copies.
- Prefer ION system heap over large carveout heaps to minimize
  permanently reserved memory:
  - drivers/staging/android/ion/*
- Reduce carveout heaps and rely on dynamic CMA where possible.

### 2.3 Reclaimable caches
- Implement shrinker callbacks for driver caches so that the VM can
  reclaim them under memory pressure.
- Release staging buffers when the device is idle or runtime-suspended.

## 3) Swap and compression techniques (4.14 tree)

### 3.1 zram (in-tree, recommended)
Enable:
- CONFIG_ZSMALLOC
- CONFIG_ZRAM
- CONFIG_ZRAM_WRITEBACK (optional, if backing device is available)

Runtime example:
1) echo 2147483648 > /sys/block/zram0/disksize
2) mkswap /dev/zram0
3) swapon -p 32758 /dev/zram0

If ZRAM_WRITEBACK is enabled:
- echo /dev/block/by-name/swapback > /sys/block/zram0/backing_dev
- echo 1 > /sys/block/zram0/writeback

### 3.2 zswap (in-tree, optional)
Enable:
- CONFIG_ZSWAP
- CONFIG_ZPOOL, CONFIG_ZBUD or CONFIG_Z3FOLD
- CONFIG_ZSMALLOC

Boot args example:
- zswap.enabled=1 zswap.compressor=lzo zswap.zpool=zsmalloc
- zswap.max_pool_percent=20

### 3.3 Dirty/writeback tuning
Reduce stalls on slow storage:
- vm.dirty_ratio = 10..15
- vm.dirty_background_ratio = 3..5
- vm.dirty_expire_centisecs = 3000..6000

## 4) Open-source features available for direct use + verification

### 4.1 Already in this tree (can enable now)
- Lowmemorykiller:
  - drivers/staging/android/lowmemorykiller.c
  - Tune /sys/module/lowmemorykiller/parameters/minfree and adj.
- Process reclaim:
  - mm/process_reclaim.c
  - Enable with /sys/module/process_reclaim/parameters/enable_process_reclaim
- zram / zswap:
  - drivers/block/zram/
  - mm/zswap.c
- KSM:
  - mm/ksm.c
- CMA:
  - mm/cma.c
- ION:
  - drivers/staging/android/ion/

Verification checklist:
- /proc/meminfo, /proc/vmstat, /proc/swaps
- /sys/block/zram0/mm_stat
- /sys/module/lowmemorykiller/parameters/*
- /sys/module/process_reclaim/parameters/*
- Android: dumpsys meminfo, lmkd stats (if used)

### 4.2 External open-source features to consider (need backport)
These are not in 4.14 by default but can be backported from upstream:
- PSI (pressure stall information) for better LMKD decisions
- MGLRU (multi-gen LRU) for improved reclaim efficiency
- DAMON/DAMON_RECLAIM for proactive reclaim and monitoring

## 5) Implementation plan (practical steps)

1) Select a base defconfig (sprd_*_defconfig) and enable:
   - CONFIG_CGROUPS, CONFIG_MEMCG, CONFIG_MEMCG_SWAP
   - CONFIG_ANDROID_LOW_MEMORY_KILLER
   - CONFIG_PROCESS_RECLAIM
   - CONFIG_ZRAM, CONFIG_ZSMALLOC, CONFIG_ZSWAP (as needed)
   - CONFIG_CMA (right-size CMA via bootargs or DT)

2) Add init scripts (init.rc) to:
   - Create and enable zram swap
   - Apply sysctl tuning for vfs_cache_pressure, swappiness, etc.
   - Apply LMK thresholds per product tier

3) Validate with real workloads:
   - app launch latency, camera/video stress, background multitask
   - OOM events, reclaim efficiency, swap in/out rates
   - slabtop and vmstat to ensure caches are reclaimable

4) Iterate thresholds and reclaim knobs based on profiling results.

<!-- Ended by Cursor ubuntu 20260209060236929 -->
