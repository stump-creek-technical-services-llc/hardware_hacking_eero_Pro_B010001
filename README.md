# eero Pro B010001

## Critical Info

```text
Serial no.: G77P-5319-088C-RNXQ
MAC Address: XXXXXXXXXXXX

Power: 9V DC, 2.67A
```

## Reference material:
* [Manufacturer reference](https://support.eero.com/hc/en-us/articles/115005333406-What-are-the-model-numbers-for-eero-and-eero-Beacon)
* [Feature comparison](https://eero.com/compare): Select `eero Pro (1-pack)`
* OpenWRT doesn't have anything for eero Pro

It appears that eero doesn't publish much about past models.
It looks like everything is in their app.

## Inside

The ID label on the bottom peels off,
and is tamper-evident.
There are two Torx T6 screws.

Six antennas

One PCB, but it's very fancy.

### Chips

#### 7476

![chip_7476_T02B.jpg](photos/chip_7476_T02B.jpg)

Google's guess is a buck converter or other power management IC.

#### Skyworks SKY85331-11 (x2)

![chip_Skyworks_SKY85331-11.jpg](photos/chip_Skyworks_SKY85331-11.jpg)

High-power 2.4 GHz WLAN Front-End Module (FEM) manufactured by Skyworks Solutions

#### Skyworks SKY85738-11

![chip_Skyworks_SKY85738-11.jpg](photos/chip_Skyworks_SKY85738-11.jpg)

5 GHz WLAN Front-End Module (FEM) from Skyworks Solutions

#### Skyworks SKY85736-11

![chip_Skyworks_SKY85738-11.jpg](photos/chip_Skyworks_SKY85738-11.jpg)

5 GHz WLAN Front-End Module (FEM) from Skyworks Solutions

#### EFR32 Mighty Gecko Wireless SoC MG1P232GG

![chip_EFR32_MG1P232GG.jpg](photos/chip_EFR32_MG1P232GG.jpg)

EFR32MG1P232GG (part of the EFR32 Mighty Gecko family) manufactured by Silicon Laboratories.
This is a high-performance Wireless System-on-a-Chip (SoC).
It is designed for low-power IoT applications and supports multiple wireless protocols, including Zigbee, Thread, and Bluetooth Low Energy (BLE).

It features a 32-bit ARM Cortex-M4 processor with a maximum frequency of 40 MHz.

#### Fairchild Semiconductor LCX08

Fairchild LCX08

![chip_Fairchild_LCX08.jpg](photos/chip_Fairchild_LCX08.jpg)

Equivalent to TI SN74LVC08A, Quadruple 2-Input Positive-AND Gate

#### Kingston 4 GiB eMMC EMMC04G-M627

![chip_Kingston_EMMC04G-M627.jpg](photos/chip_Kingston_EMMC04G-M627.jpg)

Looks pretty close to these, probably just an older model:
https://www.kingston.com/en/embedded/emmc-embedded-flash

https://www.mouser.com/catalog/specsheets/Kingston_EMMC04G-W627-M06U%20-%20v1.4.pdf
https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/5411/EMMC04G-W627-M06U.pdf

Apparently the difference between -M627 and -W627 is the temperature range.

#### Micron 512 MiB, 1866 MT/s DDR3L SDRAM

![chip_Micron_7FP45_D9SHD.jpg](photos/chip_Micron_7FP45_D9SHD.jpg)

[MT41K256M16TW-107](https://www.digikey.com/en/products/detail/micron-technology-inc/MT41K256M16TW-107-P/5956623)

#### Macronix 8 MiB SPI NOR Flash

![chip_Macronix_MX25L6433F.jpg](photos/chip_Macronix_MX25L6433F.jpg)

* 2.65-3.6V supply  
* 133 MHz
* SOP-8

[Datasheet](https://www.macronix.com/Lists/Datasheet/Attachments/8911/MX25L6433F,%203V,%2064Mb,%20v1.3.pdf)

Not directly recognized by `flashrom`. 

#### Qorvo QPF4518M

![chip_QPF4518M_1.jpg](photos/chip_QPF4518M_1.jpg)
![chip_QPF4518M_2.jpg](photos/chip_QPF4518M_2.jpg)

5 GHz Wi-Fi Front End Modules (FEMs)

#### Qualcomm WiFi SoC IPQ4019

![chip_Qualcomm_IPQ4019.jpg](photos/chip_Qualcomm_IPQ4019.jpg)

Wi-Fi System-on-a-Chip (SoC).
* ARM Cortex-A7 CPU with a clock speed of approximately 717 MHz.
* 2x2 MIMO: dual-band concurrent Wi-Fi 5 (802.11ac Wave 2) on both 2.4 GHz and 5 GHz bands.
* Includes a hardware NAT engine and traffic steering capabilities.
* USB 3.0
* PCIe 2.0
* integrated 5-port Gigabit Ethernet switch

Supposedly also appears in Google Nest Wifi and NETGEAR Orbi.

#### Qualcomm 5 GHz Wi-Fi 5 QCA9886

![chip_Qualcomm_QCA9886.jpg](photos/chip_Qualcomm_QCA9886.jpg)

high-performance 5 GHz Wi-Fi 5 (802.11ac) applications
* 2x2 MIMO
* PCIe 1.1 interface to connect with a host processor
* supports other standard interfaces like UART, SPI, and I2C.

#### TI Quadruple Bus Buffer Gate with 3-State Outputs SN74LVC125A

![chip_TI_LC125A.jpg](photos/chip_TI_LC125A.jpg)

Quadruple Bus Buffer Gate with 3-State Outputs
* TSSOP-14 package

#### TI 8-Bit Parallel-Load Shift Register LV165A

![chip_TI_LV165A.jpg](photos/chip_TI_LV165A.jpg)

8-Bit Parallel-Load Shift Register

#### Ambient Light Sensor U17

![chip_U17.jpg](photos/chip_U17.jpg)

Ambient light sensor, right near the LED.

#### TI Ethernet PHY

![chip_TI_DP83826.jpg](photos/chip_TI_DP83826.jpg)

In this case, with terrible imprint.

#### TI Mux/De-Mux HD3SS3212

![chip_TI_HD3SS3212.jpg](photos/chip_TI_HD3SS3212.jpg)

```text
HDS3212
TI 72H
Z928P
```

https://www.ti.com/lit/ds/symlink/hd3ss3212.pdf

It's part of the USB line circuitry.

## Checklist

- [x] Reference materials
  - [x] Manufacturer docs
  - [ ] Firmware updates
Only via app.
  - [ ] OpenWRT support
There isn't any.
  - [ ] Pinouts
- [x] Factory reset, no boot.
The procedure says to power up and press the button for 15 secs.
You're supposed to see a red flash,
but I only get the pulsing white.
I think this means it's already in setup/factory reset mode.
- [x] External documentation
- [x] Case opened
- [x] Internal documentation
- [x] Dumped ROM .reset
- [ ] Extracted FW parts, inspected
- [ ] Factory reset with boot
- [ ] Dumped ROM regular
- [ ] Booted
- [ ] Root shell
- [ ] Pull stats
  - [ ] `uname -a`
  - [ ] `busybox --help`
  - [ ] `cat /proc/mtd` 
- [ ] 

## Conclusion: Failed

I really wanted to look at all the hardware on this device.
Including removing the several RF cans and their frames.
Unfortunately, I damaged the device while removing them.

So I'm calling this one a failed hack,
but successful learning.

There were two of these at Goodwill the week before,
but apparently one of them got purchased.
It would be nice if I had a backup.
