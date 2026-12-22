# Mohammed Rayan

Embedded firmware, Linux kernel, and bare-metal systems engineer (Bengaluru, India).  
Focused on C, ARM64/Cortex-M bring-up, RTOS observability, and hardware-verified debugging.

---

### Upstream & Open-Source

- **Raspberry Pi Linux** — Added `ism330dhcx` Device Tree support to `i2c-sensor` overlay; verified driver binding & I²C override on Pi 5. ([Merged PR #7808](https://github.com/raspberrypi/linux/pull/7808))
- **Linux IIO (`rm3100`)** — Fixed advertised sampling frequency (`0.015 Hz` → `0.15 Hz`) across all 14 register mappings; applied to the IIO testing tree. ([Patch thread](https://lore-kernel.gnuweeb.org/linux-iio/20261128184501.3d9a8442@jic23-hlaptop/T/))
- **Zephyr RTOS** — Hardware-validated STM32 DMA stop fix on NUCLEO-F401RE (baseline 10/10 fail → patched 10/10 pass). ([Hardware test report on merged PR #125861](https://github.com/zephyrproject-rtos/zephyr/pull/125861#issuecomment-6899675046))
- **Linux IOMMU (`bcm2712`)** — RFC follow-up on subpage backing allocation for 4 KiB IOMMU page tables on 16 KiB ARM64 kernels (144 KiB → 48 KiB across 9 live tables on Pi 5). ([Mailing-list thread](https://lore-kernel.gnuweeb.org/linux-iommu/20261211151452.2672-1-mohammedrah1289@gmail.com/T/))

*Full list including Linux GPIO kselftest, ESP32-P4 SDIO recovery, and IIO RFC → [OPEN_SOURCE.md](OPEN_SOURCE.md)*

---

### Selected Systems Builds

| Project | Stack / Target | Engineering Summary & Verified Result |
| --- | --- | --- |
| **[ARGUS Probe](https://github.com/mohammedryn/Debug-probe-rebuild)** | C · RP2040 PIO · CMSIS-DAP v2 · SWD | Dual-core USB/SWD debug probe benchmarked against stock `debugprobe v2.3.1` (267.0 vs 252.4 seq reads/s). Recovered a 320-byte MMU fault record from a physical Pi 5 over CoreSight DCC without halting the target. |
| **[ARGUS Kernel](https://github.com/mohammedryn/Pi_5_Custom_kernel)** | AArch64 ASM · C · Pi 5 (BCM2712) | Bare-metal EL2 bring-up, MMU tables, exception vectors, and single-core GIC/timer preemptive RT scheduler with mutex priority inheritance (8/8 → 0/8 deadline misses in QEMU & physical Pi 5). |
| **[RTOSTwin](https://github.com/mohammedryn/RTOSTwin)** | C · STM32 Cortex-M · FreeRTOS · Python CLI | Bounded-buffer firmware trace SDK + offline Perfetto/fault analysis CLI. Decoded 48,460 events in 12 s at 2 Mbaud on NUCLEO-F401RE with zero gaps. ([Try without a board](https://github.com/mohammedryn/RTOSTwin#try-a-capture-without-a-board) · [Benchmark](https://github.com/mohammedryn/RTOSTwin/blob/main/docs/reports/guided-integration-2026-11-14.md)) |
| **[Pi 5 Scheduler Study](https://github.com/mohammedryn/Pi-5-Scheduler-)** | C (`futex`) · Linux `tracefs` · ARM64 | Quantified wakeup latency vs L2 cache locality on BCM2712 (34 µs warm vs 101 µs migrated idle; 2.24 ms vs 91 µs under contention; retained stock fair scheduler based on p99 tail). |
| **[Aurora](https://github.com/mohammedryn/Aurora---Autonomous-Mobile-Robot)** | C/C++ · ESP32-P4 FreeRTOS · ROS 2 Jazzy | Ground-up mecanum AMR with real-time motor firmware, LiDAR/IMU/encoder EKF localization, SLAM, and Nav2. ([Write-up](https://mohammedrayan.framer.website/blog/aurora---autonomous-mecanum-drive-mobile-robo)) |

---

### Technical Focus

- **Languages & Tooling:** C, C++, AArch64 Assembly, Python, CMake / Make, Git, QEMU
- **OS & Kernel:** Linux kernel (IIO, IOMMU, Device Tree, kselftest, `ftrace`/`tracefs`), FreeRTOS, Zephyr, Bare-metal ARM64 / Cortex-M
- **Hardware & Debug:** Raspberry Pi 5 (BCM2712), STM32H7 / F4, RP2040 (PIO / SWD / CMSIS-DAP), ESP32-P4, Teensy 4.1, CoreSight DCC, SPI/I²C/UART/FDCAN
