### Mohammed Rayan

Embedded firmware, Linux drivers, and bare-metal ARM work out of Bengaluru. Mostly C, FreeRTOS, and debugging things on real boards.

### Open source

- [raspberrypi/linux#7808](https://github.com/raspberrypi/linux/pull/7808): added `ism330dhcx` to the `i2c-sensor` Device Tree overlay, tested on Pi 5 (merged).
- [Linux IIO rm3100](https://lore-kernel.gnuweeb.org/linux-iio/20261128184501.3d9a8442@jic23-hlaptop/T/): fixed the 0.015 Hz vs 0.15 Hz sampling rate bug in the driver (applied to IIO testing).
- [zephyr#125861](https://github.com/zephyrproject-rtos/zephyr/pull/125861#issuecomment-6899675046): reproduced the STM32 DMA stop failure on a NUCLEO-F401RE and validated the fix on hardware.
- [linux-iommu RFC](https://lore-kernel.gnuweeb.org/linux-iommu/20261211151452.2672-1-mohammedrah1289@gmail.com/T/): follow-up on subpage backing allocation for BCM2712 IOMMU tables on 16 KiB ARM64 kernels.

More notes and mailing-list links in [OPEN_SOURCE.md](OPEN_SOURCE.md).

### System builds

- [ARGUS Probe](https://github.com/mohammedryn/Debug-probe-rebuild): RP2040 CMSIS-DAP v2 debug probe with a custom PIO SWD engine. Pulls crash records from a Pi 5 over CoreSight DCC without halting the target.
- [ARGUS Kernel](https://github.com/mohammedryn/Pi_5_Custom_kernel): bare-metal AArch64 EL2 diagnostics and a single-core preemptive RT scheduler for Pi 5.
- [RTOSTwin](https://github.com/mohammedryn/RTOSTwin): C trace SDK for Cortex-M (bare-metal / FreeRTOS) and a CLI that exports Perfetto traces and fault reports.
- [Pi 5 Scheduler Study](https://github.com/mohammedryn/Pi-5-Scheduler-): `futex` and `tracefs` benchmark measuring wakeup latency vs L2 cache locality on BCM2712.
- [Aurora](https://github.com/mohammedryn/Aurora---Autonomous-Mobile-Robot): autonomous mecanum robot with ESP32-P4 FreeRTOS motor firmware and ROS 2 Jazzy on Pi 5.
