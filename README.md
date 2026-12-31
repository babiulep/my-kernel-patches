# my-kernel-patches
## Patches for the linux kernel

These are based on the following patch series:  
- [sirlucjan](https://github.com/sirlucjan/kernel-patches.git)  
- [firelzrd](https://github.com/firelzrd)  
- [cachyos](https://github.com/CachyOS/kernel-patches.git)  
- [cachymod](https://github.com/marioroy/cachymod)

## 2026-12-31
- NEXT: fix offsets + sync with CachyMod

## 2026-12-29
- NEXT+TIP: still some offsets but basically the same patches

## 2026-12-28
- NEXT: fix offsets + update PoC Selector to v3.1.0

## 2026-12-16
- NEXT: fix offsets + added bore-7.0.2

## 2026-12-05
- NEXT: add extra flags for clang (LTO/AutoFDO)

## 2026-12-04
- NEXT: add jiffies patch when comping with clang 24

## 2026-12-02
- NEXT: update PoC Selector from v2.1.12-r8 to v2.1.13

## 2026-11-30
- NEXT: update patches

## 2026-11-28
- NEXT/TIP: add/update patches
- NEXT/NVIDIA: support the Linux 7.4/5 procfs rework and dma_fence_init() flags  
  (rewrite for dkms of [open-gpu-kernel-modules pull request 1608](https://github.com/NVIDIA/open-gpu-kernel-modules/pull/1608)

## 2026-11-26
- TIP: offset fixes + topology.c fix for PoC patch

## 2026-11-22
- NVIDIA TIP 610.57.04: add 4-rdmsr.patch because of: [tip patch](https://git.kernel.org/pub/scm/linux/kernel/git/tip/tip.git/commit/?id=c54c6715f7673a5c2fee371d2755ff355b7d403a)
- 7.4: TIP - add [cachymod patches](https://github.com/marioroy/cachymod)

## 2026-11-15
- 7.4: jiffies fixes for recent clang

## 2026-11-13
- 7.4: NEXT+TIP updates

## 2026-11-04
- 7.4: NEXT - remove zswap.patch

## 2026-10-31
- 7.4: NEXT - remove POC selector

## 2026-10-28
- 7.4: split (into TIP and NEXT) and update patches

## 2026-10-22
- 7.4: testing first patches v3

## 2026-10-19
- TIP: btrfs patch [Btrfs Brings More Performance Improvements For Linux 7.4](https://www.phoronix.com/news/Linux-7.4-Btrfs)
- TIP: add patch [reading from the page cache without folio references](https://www.phoronix.com/news/Reading-Page-Cache-WO-Folio-Ref)
- TIP: latest fixes from Piotr Gorski

## 2026-10-15
- TIP: offset fixes

## 2026-10-14
- NEXT: update patches incl. NVIDIA (experimental)

## 2026-10-12
- TIP: latest fixes from Piotr Gorski
- TIP: offset fixes

## 2026-10-09
- TIP: update patches

## 2026-10-04
- TIP: update patches
- TIP: attempt to fix POC selector for latest tip branch

## 2026-10-02
- TIP: update patches
- TIP: add kernel compile speedup patch + large folios patch (planned for 7.4)

## 2026-09-28
- TIP: update patches
- TIP: add POC selector + latest fixes from Piotr Gorski

## 2026-09-26
- TIP: update patches

## 2026-09-19
- TIP: add [fs-open.patch](https://www.phoronix.com/news/Linux-7.4-Faster-Do-Open)
- TIP+NEXT: offset fixes

## 2026-09-18
- NVIDIA NEXT 610.57.04:  
  Switch to drm_atomic_helper_crtc_create_state  
  and remove drm_atomic_helper_crtc_reset
- NVIDIA: create NEXT patches
- NEXT: add patches
- TIP: The third revision is a set of 20 patches sent out by Lorenzo Stoakes  
       for significantly speeding up kernel build times
- TIP: offset fixes

## 2026-09-15
- TIP: faster hibernate patch
- TIP: adios patch added

## 2026-09-14
- TIP: update patches for Linux 7.3-rc3

## 2026-09-12
- TIP: update patches

## 2026-09-07
- split NEXT and TIP patches

## 2026-09-06
- amneziawg update to: 3.1.20260906

## 2026-09-04
- NVIDIA 610.57.04 fix:  
  Commit e11640b9cea4e changed the function arguments of  
  dmem_cgroup_register_region() to except a struct *dmem_cgroup_init  
  instead of a u64.

## 2026-09-01
- update [zstd review patches](https://www.phoronix.com/news/In-Kernel-Zstd-BMI2-Probing)

## 2026-08-31
- update 7.3 patches

## 2026-08-30
- added 7.3 patches
- amneziawg fix: use udp window for RandomPaddingAddition (v3.1.20260828)
- amneziawg fix: disable the whole underload if DisableCookies is on (v3.1.20260828)

## 2026-08-27
* TIP: upgrade amneziawg in-tree to 3.1.20260827  

## 2026-08-13
* TIP: upgrade amneziawg in-tree to 3.1.20260812  
  (upgrade your awg/awg-quick as well: amneziawg-tools v3.1.20260812 - https://amnezia.org)

## 2026-08-08
* TIP: update Marie LRU to 0.9.3

## 2026-08-06
* TIP: amneziawg 3.0 fixes:
  - make netlink compatible with kernels less then 6.7
  - fix: keepalives are ignored with S4 and ContentPaddingAddition

## 2026-07-31
* TIP: big upgrade amneziawg in-tree to 3.0.20260731-03  
  (upgrade your awg/awg-quick as well: amneziawg-tools v3.0.20260730 - https://amnezia.org)

## 2026-07-26
* TIP: amneziawg ipv6_stub fix
* TIP: offset fixes

## 2026-07-23
* TIP: remove 23-smp-Disable-preemption-explicitly-in-__csd_lock_wait.patch
* TIP: update Marie LRU to 0.9.0

## 2026-07-21
* added TIP patches
* TIP: includes Marie LRU 0.8.1

## 2026-07-07
* linux-next tag: next-20260707
* removed Marie LRU: to much changed in NEXT
* fix offsets

## 2026-07-03
* linux-next tag: next-20260703
* add Marie LRU 0.6.6 + fix for the removal of FOLIOREF_RECLAIM_CLEAN
* NVIDIA 610.43.02 + AMNEZIAWG fix strncpy removal
* NVIDIA remove older versions
* fix offsets

## 2026-07-01
* linux-next tag: next-20260701
* update Marie LRU to 0.6.5
* remove bore patch 

## 2026-06-30
* add Marie LRU 0.6.3
* update Infinity scheduler

## 2026-06-29
* move to 7.2/NEXT
* add [infinity scheduler](https://github.com/galpt/infinity-scheduler.git) (use instead of BORE)
  (from dmesg: Infinity scheduler active: carriage=2000000 ns, smt_divisor=2)
* update bbr3 (separate entry in config)

## 2026-06-22
* mm-filemap-retry: fix offset

## 2026-06-20
* AMNEZIAWG/NVIDIA testing(!): fixes for deprecated strncpy

## 2026-06-19
* linux-next tag: next-20260619
* fix offsets

## 2026-06-12
* linux-next tag: next-20260612
* fix offsets
* remove Marie LRU patch 

## 2026-06-11
* update Marie LRU patch to 0.3.5 

## 2026-06-07
* fixes to amneziawg from mainline

## 2026-06-06
* fix offsets
* update Nap CPUIdle Governor to v0.5.0

## 2026-06-04
* fix offsets
* fix Marie LRU 0.3.1 patch

## 2026-06-03
* fix offsets
* add bore 6.6.3 patch
* add Marie LRU 0.3.1 patch

## 2026-06-02
* add Marie LRU 0.2.10 patch
* distributed build support for Clang ThinLTO
* fix offsets

## 2026-06-01
* add Marie LRU 0.2.9 patch (next-20260601)

## 2026-05-30
* update amneziawg, fix offsets for others

## 2026-05-27
* NVIDIA 610.43.02 fix: drm_atomic_state changed to drm_atomic_commit

## 2026-05-25
* remove Marie LRU 0.2.1 patch

## 2026-05-22
* fix Marie LRU 0.1.2 patch

## 2026-05-21
* fix offsets

## 2026-05-15
* update Jens Axboe's io_uring-io-slots

## 2026-05-14
* add Marie LRU 0.1.2 patch by Masahito Suzuki

## 2026-05-12
* fix amneziawg patch
* fix rt_mutex_lock patch

## 2026-05-11
* added more fixes for Jens Axboe's io_uring-io-slots
* add Jens Axboe's io_uring-io-slots

## 2026-05-07
* linux-next tag: next-20260507
* fix offsets

## 2026-05-06
* linux-next tag: next-20260506
* fixes for in-tree amneziawg
* warning fix: rt_mutex_lock patch
* NVIDIA 595.71.05 fix: drm_atomic_state changed to drm_atomic_commit

## 2026-05-02
* add bore-scheduler patch
* mglru.patch no longer needed

## 2026-04-29
* 10-uaccess.patch no longer needed

## 2026-04-28
* add bbr3
* fixes for mglru + kbuild

## 2026-04-27
* add 7.1/NEXT

## 2026-04-19
* TIP+NEXT+MAINLINE: updates

## 2026-04-16
* TIP+NEXT: update Nap CPUIdle Governor to v0.4.0

## 2026-04-15
* TIP+NEXT: update patches
* TIP+NEXT: update nap v0.3.1 to v0.3.2

## 2026-04-14
* TIP+NEXT: added [Neural Adaptive Predictor](https://github.com/firelzrd/nap)
* TIP+NEXT:  
  objtool only needed when compiling the kernel with GCC and you don't have  
  binutils-dev installed or have binutils development files in an non-standard location

## 2026-04-09
* TIP+NEXT: added objtool patch again

## 2026-04-08
* TIP: add adios and bbr3 patches
* NEXT: add adios patch

## 2026-04-05
* MAINLINE: new patches for the mainline tree
* MAINLINE: add [Piece-of-Cake](https://github.com/firelzrd/poc-selector) and [Cambyses](https://github.com/firelzrd/cambyses) patches

## 2026-04-03
* NVIDIA NEXT: add patch for 595.58.03
* NEXT: add mglru patch + fix several warnings

## 2026-04-02
* TIP+NEXT: add [vhba](https://cdemu.sourceforge.io/about/vhba/) patch to include it in-tree

## 2026-04-01
* TIP+NEXT: update patches
* TIP+NEXT: add amneziawg patch to include it in-tree

## 2026-03-31
* AMNEZIAWG TIP+NEXT: junk patch
* AMNEZIAWG NEXT: ipv6_stub patch
* TIP+NEXT: update patches

## 2026-03-28
* TIP+NEXT: rebuild patches from scratch

## 2026-03-27
* TIP+NEXT: remove Camsyses (Project Discontinued)

## 2026-03-24
* AMNEZIAWG: remove blake2s.patch, fixed in lates amneziawg

## 2026-03-20
* TIP+NEXT: add kbuild patch
* TIP+NEXT: sync patches

## 2026-03-19
* NEXT: remove POC selector (for now...)
* TIP: update Camsyses to v0.2.6
* TIP: update zstd
* TIP+NEXT: add mglru patch

## 2026-03-18
* NEXT: update Camsyses to v0.2.6
* NEXT: update zstd
* NEXT: add mglru patch

## 2026-03-16
* TIP+MEXT: update patches

## 2026-03-15
* TIP: added [Cambyses Migration Selector](https://github.com/firelzrd/cambyses) v0.1.0 by Masahito Suzuki  
  (had to disable SIMD when using Clang, works with GCC)

## 2026-03-14
* TIP: ported firelzrd's [kcompressd-unofficial](https://github.com/firelzrd/kcompressd-unofficial) patch
* TIP: downgrade BORE: from v6.7.3 to v6.6.2

## 2026-03-09
* TIP+NEXT: remove objtool patch

## 2026-03-08
* NEXT: updated patches for next-20260306
* TIP: update re-swappiness: v1.2
* TIP: added le9uo patch

## 2026-03-06
* TIP: update nap: v0.2.0r2 (fixes clang compilation)
* TIP: update POC: v2.2.8
* TIP: update BORE: v6.7.3

## 2026-03-01
* TIP: upgrade nap: v0.1.6 (one for use with gcc, one for clang)
* TIP: upgrade POC selector: v2.2.5

## 2026-02-28
* TIP: upgrade to nap v0.1.2

## 2026-02-27
* split patches between NEXT and TIP
* TIP+NEXT: upgrade POC selector patches to 2.2.0
* TIP+NEXT: added nap-v0.1.0.patch (only compiles when using GCC)
* TIP+NEXT: added Reflex-CPUFreq-Governor-v0.2.2.patch
* TIP: added re-swappiness-v1.1.patch
* TIP: add fix for unused variables in re-swappiness-v1.1.patch

## 2026-02-23
* add bbr3 and block (mq & bfq) patches

## 2026-02-17
* one NVIDIA patch for TIP & NEXT trees

## 2026-02-17
* upgrade ADIOS from 3.1.9 to 3.1.11

## 2026-02-16
* fix polly patch
* upgrade POC selector patches to 2.0.0

## 2026-02-15
* update patches (offset fixes only)
* add '[hibernate](https://lore.kernel.org/linux-mm/20260215-hibernate-perf-v2-0-cf28c75b04b7@tencent.com/)'-patch

## 2026-02-14
* upgrade POC selector patches to 2.0.0-rc3

## 2026-02-13
* TIP: new NVIDIA patch

## 2026-02-12
* upgrade POC selector patches to 2.0.0-rc2

## 2026-02-11
* upgrade POC selector patches to 1.9.4
* split NVIDIA patches for TIP & NEXT trees

## 2026-02-10
* add NVIDIA patch (in a very early stage...)
* add kernel patches, upgrade POC selector patches to 1.9.3

## 2026-02-09
* 6.19 NEXT/TIP: upgrade POC selector patches from 1.6 to 1.8.1
* 6.19 TIP: remove bbr3 patch

## 2026-02-05
* 6.19 TIP: small (offset) fixes

## 2026-02-04
* 6.19 NEXT: remove scripts/sign-file patch (fixed in linux-next-next-20260203)  
* 6.19 NEXT: upgrade POC selector patches from 1.5 to 1.6
* 6.19 TIP: upgrade POC selector patches from 1.5 to 1.6

## 2026-02-03
* 6.19: upgrade POC selector patches from 1.3 to 1.5  
* CMS_NO_SIGNING_TIME fixed in linux-next-next-20260203

## 2026-02-03
* 6.19 NEXT: add scripts/sign-file patch: build failure on OpenSSL < CMS_NO_SIGNING_TIME  
* 6.19: upgrade adios patch to 3.1.9  
* 6.19: add POC selector patches

## 2026-02-02
* 6.19: upgrade bore-scheduler to 6.6.1

## 2026-01-28
* upgrade bore-scheduler to 6.6.0

## 2026-01-27
* added 'next'-patches for NVIDIA and VHBA kernel modules

## 2026-01-26
* separate patches for TIP and NEXT trees

## 2026-01-10
* add my [wgc](https://github.com/colemar/wgc/) rewrite for amneziawg  
  currently reads the extra config entries:  
  jc, jmin, jmax, h1, h2, h3, h4, s0, s1, i1, i2
