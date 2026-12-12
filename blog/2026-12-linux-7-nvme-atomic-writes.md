# How Linux 7.x reads your SSD's atomic-write limit, and how to check yours

*Chung-Wei Lan, December 2026*

**Short version.** Since Linux 7.0, the kernel reads an NVMe drive's power-fail atomic write size only
from the namespace (NAWUPF). A drive that reports it only at the controller level (AWUPF) gets one
logical block: 4 KiB on a 4 KiB format. On Linux 6.18 the same drive gets what it declares. I
reproduced this under QEMU on three kernels and six declarations. Below: what changed, the
measurements, and three commands to see what your own drive gets.

## Untorn writes in one paragraph

A torn write is a write that is half old data, half new data after a power cut. Databases double-write
pages to survive this. Since 6.11, Linux can ask the device for an untorn write instead:
`pwritev2()` with the `RWF_ATOMIC` flag, on a file opened with `O_DIRECT`. The kernel accepts the
flag only if the write fits the limits it computed for the device, and it shows those limits in sysfs:

```sh
cat /sys/block/nvme0n1/queue/atomic_write_unit_max_bytes
```

A write that does not fit fails with `EINVAL`. Nothing is written.

## Where NVMe declares the limit

NVMe has two places for the power-fail atomic size:

| Field | Where | Unit |
|---|---|---|
| AWUPF | Identify Controller | logical blocks, 0's based |
| NAWUPF, NABSPF, NABO | Identify Namespace, used when NSFEAT.NSABP = 1 | logical blocks, 0's based |

The controller field has a problem: its unit is the logical block, but the logical block size belongs
to each namespace, and a controller can have namespaces with different formats. Kernel developers
discussed this in July 2025
([thread](https://lore.kernel.org/linux-nvme/20250707141834.GA30198@lst.de/)), and in January 2026
John Garry's patch "nvme: stop using AWUPF"
([v2](https://lore.kernel.org/linux-nvme/20260128082623.3945303-1-john.g.garry@oracle.com/), commit
[ac30cd304347](https://git.kernel.org/torvalds/c/ac30cd304347)) went into 7.0-rc3. Its commit message
explains the reasoning. From 7.0 on:

- NSABP = 1 and NAWUPF set: the atomic unit is (NAWUPF + 1) logical blocks, with a boundary from
  NABSPF.
- Anything else: one logical block. If the controller reported AWUPF, the kernel logs
  `AWUPF ignored, only NAWUPF accepted`.

One rule did not change: with NABO ≠ 0 (boundaries that do not start at LBA 0), both old and new
kernels turn atomic writes off.

## What I measured

Setup: a Lima VM on an Apple M5 MacBook, nested KVM, QEMU 10.2.1's NVMe emulation (which has
`atomic.*` options for both levels), virtme-ng, 4 KiB logical blocks. Each case boots a kernel with
one emulated drive, reads sysfs, and tries `RWF_ATOMIC` writes of 4 to 64 KiB.

| Case | Declaration | Linux 6.18 | Ubuntu 26.04 (7.0.0-44) | 7.4-rc6 |
|---|---|---|---|---|
| a | AWUPF = 16 KiB, controller only | 16384 | **4096** + log line | **4096** + log line |
| b | NSABP = 1, NAWUPF = 16 KiB | 16384 | 16384 | 16384 |
| c | NAWUPF = NABSPF = 16 KiB, NABO = 1 | 0 | 0 | 0 |
| d | both AWUPF and NAWUPF = 16 KiB | 16384 | 16384 | 16384 |
| e | nothing | 4096 | 4096 | 4096 |
| f | NAWUPF = NABSPF = 64 KiB | 65536 | 65536 | 65536 |

The numbers are `atomic_write_unit_max_bytes`. In all 18 runs, the largest `RWF_ATOMIC` write the
kernel accepted was the same number. In case a on 7.x, the 8 KiB and 16 KiB writes failed with
`EINVAL`; on 6.18 they went through. A small model of both kernels' rules
([`atomic_view.py`](https://github.com/Jhongwe1/keel-ssd/blob/main/tools/atomic_view.py)) predicted all
18 results.

To run case a yourself, give QEMU an NVMe controller with only the controller-level field
(`awupf=3` means 4 blocks, 16 KiB):

```sh
qemu-img create -f raw /tmp/nvm.img 1G
OPTS="-drive file=/tmp/nvm.img,if=none,id=nvm,format=raw"
OPTS="$OPTS -device nvme,id=nvme0,serial=test0001,atomic.awun=3,atomic.awupf=3"
OPTS="$OPTS -device nvme-ns,drive=nvm,bus=nvme0,nsid=1,logical_block_size=4096,physical_block_size=4096"
vng -r <kernel-tree> --user root --qemu-opts="$OPTS"
```

For case b, drop the two `atomic` options from `nvme` and add `,atomic.nawun=3,atomic.nawupf=3` to
`nvme-ns`. The probe that tries the writes is 15 lines of Python: open the device with `O_DIRECT`,
call `os.pwritev(fd, [buf], 0, 0x40)` (0x40 is `RWF_ATOMIC`) for each size, print the result.
It writes to the device, so use it only on an emulated or scratch disk.

## Same drive, different kernel

The change was not backported. As of early December 2026, linux-6.12.y (6.12.121), linux-6.18.y
(6.18.67) and CentOS Stream 10 (the base of RHEL 10) still fall back to AWUPF. Ubuntu 26.04 LTS ships
7.0 and does not. So a drive that reports only AWUPF keeps 16 KiB atomic writes on an LTS kernel, and
loses them when the machine moves to 7.x. An application that uses `RWF_ATOMIC` sees `EINVAL` where it
used to succeed, or, if it checks the limit first, quietly falls back to its slower path.

## Check your own drive

Three read-only commands. Nothing here writes to the drive.

```sh
# 1. What the kernel gave you
grep . /sys/block/nvme*n1/queue/atomic_write_unit_max_bytes

# 2. What the drive declares (nvme-cli)
nvme id-ctrl /dev/nvme0 | grep -E '^(awun|awupf) '
nvme id-ns /dev/nvme0n1 | grep -E '^(nsfeat|nawun|nawupf|nabsn|nabo|nabspf) '

# 3. Both kernels' view, side by side
nvme id-ctrl /dev/nvme0 -o json > ctrl.json
nvme id-ns /dev/nvme0n1 -o json > ns.json
python3 atomic_view.py ctrl.json ns.json
```

How to read it: if `awupf` is not 0 but `nawupf` is 0 (or bit 1 of `nsfeat`, NSABP, is clear), Linux
7.x gives you one logical block, whatever AWUPF says. If you see the log line, that is why.

Two limits to keep in mind:

1. **A declaration is not behavior.** These fields are the drive's promise. Whether the drive keeps
   it across a real power cut is a different question, and these commands cannot answer it.
2. **The log line appears once per boot.** The kernel uses `dev_info_once()`, so on a machine with
   several AWUPF-only drives, only the first one is named. Check each drive with the commands above,
   not with `dmesg`. I sent a patch to print it once per controller:
   [linux-nvme](https://lore.kernel.org/r/20261212121003.325290-1-zwwe1f@gmail.com).

## What I want to know next

Nobody seems to know how many drives in the field report only AWUPF. John Garry
[asked on the list](https://lore.kernel.org/linux-nvme/4d7650b4-a0c1-4988-a886-e0431def7844@oracle.com/)
in July 2025, and the question is still open. I am building a small, privacy-preserving way to collect these
fields (no serial numbers, no IDs) and will write about it when it is ready. If you run the commands
above on interesting hardware, I would like to hear what you see.

---

*How this was made: the measurements were run on my machine. Claude Code (an AI coding assistant)
helped write the test scripts and draft this post; I checked every number against the raw logs.*
