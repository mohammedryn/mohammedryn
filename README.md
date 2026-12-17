# Mohammed Rayan

I build embedded firmware and the tools I use to debug it on real boards.

[Portfolio](https://mohammedrayan.framer.website/) · [LinkedIn](https://www.linkedin.com/in/mohammed-rayan-117b411b2/) · [Open-source contributions](OPEN_SOURCE.md)

## What I’m working on

**[RTOSTwin](https://github.com/mohammedryn/RTOSTwin)** records task and application events from Cortex-M firmware and turns them into offline reports and Perfetto timelines. The benchmark below shows how changing the recorder buffer, service budget, and UART rate affected a FreeRTOS capture on an STM32F401RE.

[![Animated comparison of three FreeRTOS capture runs on STM32F401RE. The final run decoded 48,460 events in 12 seconds with no reported gaps or device loss.](rtostwin-benchmark.svg)](https://github.com/mohammedryn/RTOSTwin/blob/main/docs/reports/guided-integration-2026-11-14.md)

[Try a capture without a board](https://github.com/mohammedryn/RTOSTwin#try-a-capture-without-a-board) · [Read the hardware benchmark](https://github.com/mohammedryn/RTOSTwin/blob/main/docs/reports/guided-integration-2026-11-14.md)

## Selected builds

| Project | What I built |
| --- | --- |
| **[Aurora](https://github.com/mohammedryn/Aurora---Autonomous-Mobile-Robot)** | A mobile robot with ROS 2 on a Raspberry Pi 5 and FreeRTOS motor control on an ESP32-P4. The hardest part for me was getting LiDAR, IMU, and wheel encoder data to work together for localization. [Build write-up](https://mohammedrayan.framer.website/blog/aurora---autonomous-mecanum-drive-mobile-robo) |
| **[ARGUS](https://github.com/mohammedryn/Debug-probe-rebuild)** | A Pico W SWD probe that I used to recover a 320-byte MMU fault record and locate the faulting instruction in my [AArch64 kernel](https://github.com/mohammedryn/Pi_5_Custom_kernel). |

## Open-source contributions

- **Raspberry Pi Linux** — added the ISM330DHCX sensor Device Tree overlay. [Merged PR](https://github.com/raspberrypi/linux/pull/7808)
- **Zephyr** — tested the STM32 DMA stop fix on hardware. The baseline failed 10/10 attempts and the patched build passed 10/10. [Test report on the merged PR](https://github.com/zephyrproject-rtos/zephyr/pull/125861#issuecomment-6899675046)
- **Linux IOMMU** — sent an RFC follow-up on sharing backing pages for BCM2712 IOMMU tables. [Mailing-list thread](https://lore-kernel.gnuweeb.org/linux-iommu/20261211151452.2672-1-mohammedrah1289@gmail.com/T/)

[More contributions and hardware results](OPEN_SOURCE.md)
