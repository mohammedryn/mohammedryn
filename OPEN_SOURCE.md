# Open-source contributions

[Back to profile](README.md)

| Project | Status | My contribution |
| --- | --- | --- |
| **Raspberry Pi Linux · ISM330DHCX** | Merged | Added Device Tree support to the `i2c-sensor` overlay. Verified that the driver bound on Raspberry Pi 5 and that the I²C address override worked. [PR #7808](https://github.com/raspberrypi/linux/pull/7808) |
| **Zephyr · STM32 DMA** | Hardware validation on a merged PR | Tested stopping DMA before starting it on an STM32F401RE. The baseline failed 10/10 and the patch passed 10/10. A started-transfer control passed on both builds. [Hardware test report](https://github.com/zephyrproject-rtos/zephyr/pull/125861#issuecomment-6899675046) |
| **Linux IIO · RM3100** | Applied to the IIO testing tree | Corrected the advertised sampling rate from 0.015 Hz to 0.15 Hz and checked all 14 rate-to-register mappings. [Patch thread](https://lore-kernel.gnuweeb.org/linux-iio/20261128184501.3d9a8442@jic23-hlaptop/T/) |
| **Linux IIO · ISM330DHCX** | RFC | Tested the OIS guard for the ±4000°/s gyroscope scale using I²C register traces on Raspberry Pi 5. [RFC discussion](https://lore-kernel.gnuweeb.org/linux-iio/20261205212724.0ef361e2@jic23-hlaptop/T/) |
| **ESP32-P4 Linux · SDIO Wi-Fi** | PR submitted | Kept the SDIO clock running through reset so the ESP32-C6 Wi-Fi coprocessor could recover. Checked 20/20 resets on the development image and TCP traffic before and after reset on the final PR image. [PR #66](https://github.com/tsuyoshi-otake/m5stamp-p4-c6-linux/pull/66) |
| **Linux IOMMU · BCM2712** | RFC follow-up | Built on the subpage-allocation RFC. Nine live 4 KiB tables used 48 KiB of backing memory instead of 144 KiB on Raspberry Pi 5 with 16 KiB kernel pages. Used ftrace to verify that 24 detached tables were freed after the hardware flush. [Mailing-list thread](https://lore-kernel.gnuweeb.org/linux-iommu/20261211151452.2672-1-mohammedrah1289@gmail.com/T/) |

**[Back to Mohammed Rayan’s profile](https://github.com/mohammedryn)**
