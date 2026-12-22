# Open-source contributions

[Back to profile](README.md)

| Project | Status | My contribution |
| --- | --- | --- |
| **Raspberry Pi Linux · ISM330DHCX** | Merged | Added Device Tree support to the `i2c-sensor` overlay. Verified driver binding on Raspberry Pi 5 and I²C address override behavior. [PR #7808](https://github.com/raspberrypi/linux/pull/7808) |
| **Linux IIO · RM3100** | Applied to IIO testing tree | Corrected the advertised sampling rate from `0.015 Hz` to `0.15 Hz` and verified all 14 rate-to-register mappings. [Patch thread](https://lore-kernel.gnuweeb.org/linux-iio/20261128184501.3d9a8442@jic23-hlaptop/T/) |
| **Zephyr · STM32 DMA** | Hardware validation on PR | Tested stopping DMA before starting it on an STM32F401RE. Baseline failed 10/10 and the patched build passed 10/10; started-transfer control passed on both. [Hardware test report](https://github.com/zephyrproject-rtos/zephyr/pull/125861#issuecomment-6899675046) |
| **Tenstorrent `tt-kmd` · BAR/TLB mmap** | PR open | Widened the 8 PCI BAR/TLB mmap slot stride from 64 GiB to 1 TiB so devices with >64 GiB BARs (e.g., 128 GiB / 512 GiB BAR4) do not alias into subsequent WC/TLB slots in `tenstorrent_mmap()`. [PR #372](https://github.com/tenstorrent/tt-kmd/pull/372) |
| **Tenstorrent `tt-umd` · RTL sim shutdown** | PR open | Added a cancellable NNG AIO receiver in `RtlSimChannel` so detaching the last user cancels an idle receive instead of stalling shutdown for ~5 seconds. [PR #4399](https://github.com/tenstorrent/tt-umd/pull/4399) |
| **ESP32-P4 Linux · SDIO Wi-Fi** | PR open | Kept the SDIO clock running through reset so the ESP32-C6 Wi-Fi coprocessor recovers cleanly. Verified 20/20 resets on the dev image and TCP traffic before/after reset on the final PR image. [PR #66](https://github.com/tsuyoshi-otake/m5stamp-p4-c6-linux/pull/66) |
| **Linux GPIO · `gpio-sim` kselftest** | Patch submitted | Submitted a kselftest patch rejecting empty `gpio-sim` simulator names (`chip_name`/`dev_name`) instead of silently proceeding. [Mailing-list patch](https://lore-kernel.gnuweeb.org/linux-gpio/20261120211339.79567-1-mohammedrah1289%40gmail.com/) |
| **Linux IOMMU · BCM2712** | RFC follow-up | Built on the subpage-allocation RFC for ARM64 16 KiB kernels: 9 live 4 KiB tables used 48 KiB of backing memory instead of 144 KiB on Raspberry Pi 5, with ftrace verifying 24 detached tables freed after hardware flush. [Mailing-list thread](https://lore-kernel.gnuweeb.org/linux-iommu/20261211151452.2672-1-mohammedrah1289@gmail.com/T/) |
| **Linux IIO · ISM330DHCX** | RFC | Tested the OIS guard for the ±4000°/s gyroscope scale using I²C register traces on Raspberry Pi 5. [RFC discussion](https://lore-kernel.gnuweeb.org/linux-iio/20261205212724.0ef361e2@jic23-hlaptop/T/) |

**[Back to Mohammed Rayan’s profile](https://github.com/mohammedryn)**
