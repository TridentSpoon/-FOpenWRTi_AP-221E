# OpenWrt port — Fortinet FortiAP 221E

An in-progress OpenWrt port for the **FortiAP 221E (FAP-221E)**, a dual-band
802.11ac Wave 2 access point. There is no upstream OpenWrt support for this
model; the closest existing ports are the FAP-221-B/C (ath79) and the
FAP-421E (ipq806x), none of which share this board.

> **Status: builds cleanly, never booted on hardware.**
> Everything here is derived from a running stock unit plus the Qualcomm
> reference design. Several values are inferred rather than measured — see
> [Unverified](#unverified) before flashing anything.

## Hardware

Read from a live Gen2 unit via the stock FortiAP CLI.

| | |
|---|---|
| SoC | Qualcomm **IPQ4019**, quad-core ARM Cortex-A7 |
| RAM | 256 MB (≈235 MB usable) |
| Flash | 32 MB SPI-NOR, Macronix MX25L25635E |
| WLAN | IPQ4019 on-die 2x2 2.4 GHz + 2x2 5 GHz |
| Switch | integrated ESS, QCA8075 "Malibu" PHY, chip version `0x1401` |
| Ethernet | 1x 1000Base-T (802.3at PoE, or 12 Vdc 2 A) |
| USB | 1x USB 3.0 (xHCI) |
| Button | WPS on `gpio63` |
| Serial | `ttyMSM0` @ `0x78af000`, **9600 8N1**, header **J44** (internal) |
| Bluetooth | BLE present (`/sbin/ble` in stock firmware) |

Stock firmware sampled: `FortiAP-221E v7.4,build0529,230608 (GA)`,
BIOS `04000009`.

### Hardware revisions

Fortinet ships at least three generations of the 221E and they are **not
interchangeable**. Two observed units:

| | Gen1 | Gen2 |
|---|---|---|
| HWID | `C1AF91-03AA-0000` | `C1AH98-02AA-0000` |
| Part number | `P20830-03-01` | `P23607-02-01` |
| Date | 2018-02 | 2021 |
| Origin | Taiwan | China |

This port targets **Gen2**. The stock device tree names its LED node
`/soc/gpio-leds-gen2/`, confirming Fortinet branches on revision — so Gen1
may differ in GPIO assignments or more.

## Flash layout

Stock Qualcomm QSDK layout, transcribed from the boot log:

| Offset | Size | Label |
|---|---|---|
| `0x0000000` | 256K | `0:SBL1` |
| `0x0040000` | 128K | `0:MIBIB` |
| `0x0060000` | 384K | `0:QSEE` |
| `0x00c0000` | 64K | `0:CDT` |
| `0x00d0000` | 64K | `0:DDRPARAMS` |
| `0x00e0000` | 64K | `0:APPSBLENV` |
| `0x00f0000` | 512K | `0:APPSBL` (U-Boot) |
| `0x0170000` | 64K | `0:ART` (radio calibration) |
| `0x0180000` | 4M | `0:HLOS` (kernel) |
| `0x0580000` | 22M | `rootfs` |
| `0x1b80000` | 2432K | `reserved` |
| `0x1de0000` | 512K | `config` |
| `0x1e60000` | 1600K | `reserved2` |
| `0x1ff0000` | 64K | `0:MFGDATA` (base MAC, serial, regcode) |

### Kernel size constraint

`0:HLOS` is only 4 MB, sized for Fortinet's 2016-era kernel. A current
OpenWrt kernel does **not** fit with gzip (5,366,524 bytes). This port uses
`Device/FitImageLzma`, giving **3,929,560 bytes — 264 KB of headroom**.

That margin will not survive much kernel growth. The durable fix is to merge
`0:HLOS` and `rootfs` into a single 26 MB firmware partition; they are
contiguous, so this should work, but it depends on how the stock U-Boot
locates the kernel. Check `printenv` at the U-Boot prompt before attempting it.

## Unverified

Guesses in the device tree, pending a first boot:

- **SPI chip-select GPIO** — `gpio54`, copied from the Sophos APX 120.
  Standard for IPQ4019, but if wrong the flash will not probe.
- **Switch port** — the board has one RJ45; all five ports are enabled so
  whichever is wired comes up. Trim once identified.
- **LED GPIOs** — omitted entirely. Stock exposes `power`, `bluetooth`,
  `eth1G`, `wifi0`, `wifi1`; the numbers are not in the boot log and should
  be read from the stock DTB once OpenWrt is running from RAM.
- **WiFi calibration offsets** — ART `0x1000` and `0x5000`, `0x2f20` each.
  Good confidence: the stock `/tmp/wifi{0,1}.caldata` files are 12064 bytes,
  which is exactly `0x2f20`.

## Console quirk

Fortinet put the **Linux** console on a USB-serial dongle
(`/sbin/getty -L /dev/ttyUSB0 9600`, with the `pl2303` driver built in), not
on the SoC UART. This explains the stock boot message
`Warning: unable to open an initial console`.

Practical consequence: on J44 you will see **U-Boot output and then silence**
once the stock kernel starts. That is expected, not a wiring fault. U-Boot
itself uses `ttyMSM0`, which is all that matters for TFTP.

## Building

```sh
git clone https://github.com/openwrt/openwrt
cd openwrt
git apply /path/to/0001-ipq40xx-add-support-for-Fortinet-FAP-221E.patch
make menuconfig     # Target: ipq40xx / generic, Profile: Fortinet FAP-221E
make -j$(nproc)
```

Outputs:

- `openwrt-ipq40xx-generic-fortinet_fap-221e-initramfs-uImage.itb` — RAM only
- `openwrt-ipq40xx-generic-fortinet_fap-221e-squashfs-sysupgrade.bin` — flash

Building as root needs `FORCE_UNSAFE_CONFIGURE=1`.

## Installing

**Do not write to flash before the initramfs has booted.**

1. Open the case, attach a **3.3 V** USB-TTL adapter to J44 — GND, RX, TX
   only. Leave VCC disconnected; the board is powered by PoE or the barrel
   jack, and backfeeding 3.3 V into a live board kills units. Never use an
   RS-232 level cable (such as the FortiGate's RJ45 console cable) on this
   header — it will destroy the SoC UART.
2. Connect at **9600 8N1**, interrupt U-Boot, and record `printenv` and `help`.
3. **Dump the stock flash** over TFTP. FortiAP firmware is unobtainable
   without a Fortinet support contract; without a dump there is no way back.
4. TFTP the `.itb` into RAM and boot it. This touches nothing — power-cycle
   and FortiOS returns.
5. Only once that boots cleanly, consider `sysupgrade`.

## Licence

The device tree is GPL-2.0-or-later OR MIT, matching OpenWrt.
