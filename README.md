# Mohammed Rayan

Embedded firmware, Linux kernel, and bare-metal systems — plus the debug tools I build to verify them on real hardware.

[Open-source contributions](OPEN_SOURCE.md) · [LinkedIn](https://www.linkedin.com/in/mohammed-rayan-117b411b2/) · [Robotics Portfolio](https://mohammedrayan.framer.website/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mohammedryn/mohammedryn/profile-snake/contribution-snake-dark.svg">
  <img alt="A purple pixel snake moving across Rayan’s GitHub contribution graph" src="https://raw.githubusercontent.com/mohammedryn/mohammedryn/profile-snake/contribution-snake.svg">
</picture>

## Selected builds

| Project | What I built |
| --- | --- |
| **[ARGUS Probe](https://github.com/mohammedryn/Debug-probe-rebuild)** & **[ARGUS Kernel](https://github.com/mohammedryn/Pi_5_Custom_kernel)** | Dual-core RP2040 CMSIS-DAP v2 / PIO SWD probe and bare-metal AArch64 Raspberry Pi 5 kernel (EL2 MMU/exceptions + preemptive RT scheduler with priority inheritance: 8/8 → 0/8 deadline misses). Recovered a 320-byte MMU fault record over CoreSight DCC without halting the target. |
| **[RTOSTwin](https://github.com/mohammedryn/RTOSTwin)** | Cortex-M C trace SDK (bare-metal & FreeRTOS) and offline Perfetto/fault analysis CLI. Decoded 48,460 events in 12 s at 2 Mbaud on STM32F401RE with zero gaps. ([Try without a board](https://github.com/mohammedryn/RTOSTwin#try-a-capture-without-a-board) · [Benchmark](https://github.com/mohammedryn/RTOSTwin/blob/main/docs/reports/guided-integration-2026-11-14.md)) |
| **[Pi 5 Scheduler Study](https://github.com/mohammedryn/Pi-5-Scheduler-)** | C `futex` + `tracefs` benchmark measuring wakeup latency vs L2 cache locality on BCM2712 (34 µs warm-core vs 101 µs migrated when idle; 2.24 ms vs 91 µs under contention). |
| **[Aurora](https://github.com/mohammedryn/Aurora---Autonomous-Mobile-Robot)** | Autonomous mecanum-drive mobile robot with ESP32-P4 FreeRTOS motor firmware and ROS 2 Jazzy SLAM/Nav2 on Raspberry Pi 5. ([Build write-up](https://mohammedrayan.framer.website/blog/aurora---autonomous-mecanum-drive-mobile-robo)) |

## Open-source contributions

- **Raspberry Pi Linux** — added `ism330dhcx` Device Tree support to `i2c-sensor` overlay, hardware-verified on Pi 5. [Merged PR #7808](https://github.com/raspberrypi/linux/pull/7808)
- **Linux IIO (`rm3100`)** — corrected advertised sampling rate (`0.015 Hz` → `0.15 Hz`) across all 14 register mappings; applied to the IIO testing tree. [Patch thread](https://lore-kernel.gnuweeb.org/linux-iio/20261128184501.3d9a8442@jic23-hlaptop/T/)
- **Tenstorrent (`tt-kmd` & `tt-umd`)** — Linux PCI driver fix widening BAR/TLB mmap slot stride to 1 TiB for >64 GiB BARs ([PR #372](https://github.com/tenstorrent/tt-kmd/pull/372)) and UMD cancellable NNG AIO fix for RTL simulator shutdown ([PR #4399](https://github.com/tenstorrent/tt-umd/pull/4399)).
- **Zephyr RTOS** — hardware-validated the STM32 DMA stop fix on NUCLEO-F401RE (baseline 10/10 fail → patched 10/10 pass). [Test report on PR #125861](https://github.com/zephyrproject-rtos/zephyr/pull/125861#issuecomment-6899675046)
- **Linux IOMMU (`bcm2712`)** — RFC follow-up on subpage backing allocation for 4 KiB IOMMU page tables on 16 KiB ARM64 kernels (144 KiB → 48 KiB across 9 live tables on Pi 5). [Mailing-list thread](https://lore-kernel.gnuweeb.org/linux-iommu/20261211151452.2672-1-mohammedrah1289@gmail.com/T/)

[All 9 contributions and hardware results →](OPEN_SOURCE.md)
