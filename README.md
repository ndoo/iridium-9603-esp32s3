# Iridium 9603 ESP32S3

A battery-powered Iridium Short Burst Data (SBD) communicator on one 35 × 60 mm two-layer board: an Iridium 9603N modem and a u-blox MAX-M10S GNSS receiver share a single external antenna through an RF switch, and an ESP32-S3 SiP (ESP32-S3-PICO-1-N8R2, U1) has its own 2.4 GHz PCB trace antenna. A LiPo cell on J3 powers the board and charges from the USB-C port (J1), a supercapacitor charger (U2) supplies the modem's transmit bursts, and a 4-pin header (J5) carries I²C and switched 3.3 V for an add-on board.

This page documents the hardware: the block diagram, the hardware revision scheme and the GPIO assignment of each revision. The schematic is the source of truth, and net names below are the names used in it.

## Block diagram

Arrows are labelled with the nets that run between the blocks, using the net names in the schematic. GPIO numbers appear only in the [GPIO assignment](#gpio-assignment).

```mermaid
flowchart TB
    USB["J1<br/>USB-C"]
    BAT["J3<br/>LiPo cell and thermistor"]
    PWR["Charger and power path<br/>U5 TP4056, Q3, D5"]
    SCC["Supercap charger<br/>and modem switch<br/>U2 LTC3225, C7, C8, Q1, Q2"]
    REG["Regulators<br/>U3 +3V3<br/>U8 +3V3_SW"]
    UI["SW1 boot button<br/>SW2 reset button<br/>TP1, TP2 UART0"]
    MCU["U1<br/>ESP32-S3-PICO-1-N8R2"]
    J5["J5 header<br/>Q4 supply switch"]
    LED["D4<br/>SK6812 side LED"]
    BLE["AE1<br/>2.4 GHz antenna"]
    MODEM["U4<br/>Iridium 9603N"]
    GNSS["U6<br/>MAX-M10S GNSS"]
    RFSW["U7<br/>JSW2-63DR+ RF switch"]
    FL1["FL1<br/>GNSS SAW filter"]
    ANT["J2 SMA<br/>external antenna"]

    USB -.->|"VBUS"| PWR
    BAT <-.->|"+BATT<br/>BATT_THERM"| PWR
    PWR -.->|"VSYS"| SCC
    PWR -.->|"VSYS"| REG
    USB <-->|"USBD+<br/>USBD-"| MCU
    PWR -->|"LIPO_CHRG<br/>LIPO_DONE<br/>BAT_ADC<br/>VBUS_SENSE"| MCU
    REG -.->|"+3V3"| MCU
    MCU -->|"+3V3_SW_EN"| REG
    MCU <-->|"SC_EN<br/>SC_HICHG<br/>IRIDIUM_VDD_EN<br/>SC_PGOOD<br/>SC_ADC"| SCC
    UI -->|"GPIO0_BOOT<br/>MCU_EN"| MCU
    SCC -.->|"IRIDIUM_VDD"| MODEM
    REG -.->|"+3V3_SW"| GNSS
    MCU <-->|"IRIDIUM_EN<br/>IRIDIUM_RXI<br/>IRIDIUM_TXO<br/>IRIDIUM_RING<br/>IRIDIUM_AVAILABLE<br/>IRIDIUM_PGOOD"| MODEM
    MCU <-->|"GNSS_RXI<br/>GNSS_TXO<br/>GNSS_1PPS"| GNSS
    MCU -->|"I2C1_SDA<br/>I2C1_SCL<br/>J5_PWR_EN_N"| J5
    MCU -->|"LED_DATA"| LED
    J5 -.->|"J5_VCC"| LED
    MCU ==>|"MCU_RF"| BLE
    MODEM ==>|"RF_IRIDIUM"| RFSW
    MODEM -->|"IRIDIUM_PGOOD"| RFSW
    RFSW ==>|"RF_ANT"| ANT
    RFSW ==>|"RF_GNSS"| FL1
    FL1 ==>|"RF_IN"| GNSS

    classDef board fill:#eef3fb,stroke:#3b5b92,color:#111
    classDef rf fill:#fdf1e7,stroke:#a35a12,color:#111
    class MCU,MODEM,GNSS board
    class RFSW,ANT,BLE,FL1 rf
```

| Arrow | Meaning |
|---|---|
| Dotted | Power rail |
| Thin solid | Digital or analog signal, in the direction of the arrow |
| Thick | RF path |
| Two-headed | Signals in both directions |

Reference designators match the schematic and the board. The modem's RF output reaches the RF switch through J4, a U.FL socket that connects to the 9603N's RF connector with a short cable. `IRIDIUM_PGOOD` appears twice because it is both a signal to the MCU and the control input of the RF switch: while the modem's supply is up, the switch routes the antenna to the modem, and with the modem off it routes the antenna to the GNSS receiver. D3 supplies the switch from either `+3V3_SW` or `IRIDIUM_PGOOD` through the `RFSW_VDD` rail.

### Power rails

| Rail | Source | Feeds |
|---|---|---|
| `VBUS` | J1 | U5 charger input, Q3 gate, D5, `VBUS_SENSE` divider, U9 ESD protection |
| `+BATT` | J3 and U5 | Q3, `BAT_ADC` divider |
| `VSYS` | `VBUS` through D5, or `+BATT` through Q3 when USB is absent | U3, U8, U2 and the `SC_VSEL` strap |
| `+3V3` | U3 (XC6220B331MR) from `VSYS` | U1, U6 backup supply, J5 switch Q4, pull-ups |
| `+3V3_SW` | U8 (XC6220B331MR) from `VSYS`, enabled by `+3V3_SW_EN` | U6 supply and I/O, `RFSW_VDD` diode input |
| `SC_VOUT` | U2 (LTC3225) from `VSYS`, stored in C7 and C8 | Q1 source, `SC_ADC` divider |
| `IRIDIUM_VDD` | `SC_VOUT` through Q1, switched by Q2 from `IRIDIUM_VDD_EN` | U4 external power pins |
| `J5_VCC` | `+3V3` through Q4, switched by `J5_PWR_EN_N` | J5 pin headers, D4, `I2C1_SDA` and `I2C1_SCL` pull-ups |
| `RFSW_VDD` | `+3V3_SW` or `IRIDIUM_PGOOD` through D3 | U7 supply and enable |

Q3 conducts from the battery when `VBUS` is absent and D5 carries `VBUS` to `VSYS` when it is present, so the TP4056 sees only the cell's charge current on `+BATT` while the rest of the board runs from `VSYS`. Solder jumpers JP1 and JP2 set J5 pins 1 and 2: as shipped, pin 1 is GND and pin 2 is `J5_VCC`, and cutting a bridge and bridging the other pair swaps the pin. JP3 sets the temperature input of U5: as shipped it connects `BATT_THERM` from J3, and the other position ties the input to GND.

### RF paths

| Net | From | To |
|---|---|---|
| `RF_ANT` | U7 pad 2 | J2 SMA, the shared external antenna |
| `RF_GNSS` | U7 pad 11 | FL1 SAW filter, then U6 `RF_IN` |
| `RF_IRIDIUM` | U7 pad 5 | J4 U.FL, then a cable to the 9603N |
| `MCU_RF` | U1 pin 1 | L1 (0 Ω) and AE1 for the ESP32-S3's 2.4 GHz radio; C18 and C19 are shunt pads for tuning, not fitted |

`RFSW_CTL` is pulled to `RFSW_VDD` by R24, which selects the GNSS port, and Q7 pulls it to GND while `IRIDIUM_PGOOD` is high, which selects the modem port. FL1 sits between the switch's GNSS port and the receiver because the switch leaks part of the modem's transmit power into that port.

## Hardware revisions

Hardware revisions follow [semantic versioning](https://semver.org). The revision number is also the name of the git tag and the column title in the GPIO table, so a pin that moves between revisions shows up as a changed cell in one row.

- **MAJOR**: a respin that changes the GPIO table or uses pin-incompatible footprints.
- **MINOR**: a backward-compatible change, such as a new function on a free pin or a same-pinout part swap.
- **PATCH**: a silkscreen, BOM or documentation change with no electrical effect.

Revisions `0.x.y` form the prototype series. `1.0.0` is the first revision declared ready for use.

| Revision | Description |
|---|---|
| `v0.1.0` | First prototype and first orderable PCB |

A revision is released by tagging the commit that carries its design files, pushing the tag and publishing a GitHub release for it, which rebuilds the project site:

```sh
git tag -a v0.1.0 -m "Hardware v0.1.0"
git push origin v0.1.0
gh release create v0.1.0 --verify-tag --title "Hardware v0.1.0"
```

## GPIO assignment

One row per usable GPIO of the ESP32-S3-PICO-1-N8R2. GPIO22 to GPIO25 do not exist on the chip, and GPIO26 to GPIO32 connect to the in-package flash and PSRAM. `—` means the pin has no connection on the board. The capabilities column lists the pin functions that matter on this board: `RTC` pins can wake the chip from deep sleep and work in the ULP coprocessor, and `ADC1`/`ADC2` is the ADC unit and channel.

| GPIO | SiP pin | Chip capabilities | `v0.1.0` |
|---|---|---|---|
| 0 | 5 | RTC, strapping (boot mode) | `GPIO0_BOOT` |
| 1 | 6 | RTC, ADC1_CH0 | `+3V3_SW_EN` |
| 2 | 7 | RTC, ADC1_CH1 | `IRIDIUM_EN` |
| 3 | 8 | RTC, ADC1_CH2, strapping (JTAG source) | `IRIDIUM_RXI` |
| 4 | 9 | RTC, ADC1_CH3 | `IRIDIUM_TXO` |
| 5 | 10 | RTC, ADC1_CH4 | `IRIDIUM_RING` |
| 6 | 11 | RTC, ADC1_CH5 | `IRIDIUM_AVAILABLE` |
| 7 | 12 | RTC, ADC1_CH6 | `IRIDIUM_PGOOD` |
| 8 | 13 | RTC, ADC1_CH7 | `IRIDIUM_VDD_EN` |
| 9 | 14 | RTC, ADC1_CH8 | `SC_ADC` |
| 10 | 15 | RTC, ADC1_CH9 | `BAT_ADC` |
| 11 | 16 | RTC, ADC2_CH0 | `SC_HICHG` |
| 12 | 17 | RTC, ADC2_CH1 | `VBUS_SENSE` |
| 13 | 18 | RTC, ADC2_CH2 | `SC_PGOOD` |
| 14 | 19 | RTC, ADC2_CH3 | `SC_EN` |
| 15 | 21 | RTC, ADC2_CH4, 32 kHz crystal | `MCU_32K_OUT` |
| 16 | 22 | RTC, ADC2_CH5, 32 kHz crystal | `MCU_32K_IN` |
| 17 | 23 | RTC, ADC2_CH6 | `LIPO_CHRG` |
| 18 | 24 | RTC, ADC2_CH7 | `LIPO_DONE` |
| 19 | 25 | RTC, ADC2_CH8, USB D− | `USBD-` |
| 20 | 26 | RTC, ADC2_CH9, USB D+ | `USBD+` |
| 21 | 27 | RTC | — |
| 33 | 38 | — | — |
| 34 | 39 | — | — |
| 35 | 40 | — | — |
| 36 | 41 | — | — |
| 37 | 42 | — | — |
| 38 | 43 | — | `I2C1_SDA` |
| 39 | 44 | JTAG MTCK | `GNSS_RXI` |
| 40 | 45 | JTAG MTDO | `J5_PWR_EN_N` |
| 41 | 47 | JTAG MTDI | `I2C1_SCL` |
| 42 | 48 | JTAG MTMS | `GNSS_1PPS` |
| 43 | 49 | UART0 TX | TP1 |
| 44 | 50 | UART0 RX | TP2 |
| 45 | 51 | strapping (VDD_SPI voltage) | `LED_DATA` |
| 46 | 52 | strapping (boot mode, ROM log) | `GNSS_TXO` |
| 47 | 37 | SPICLK_P pad | — |
| 48 | 36 | SPICLK_N pad | — |

### Signal details for `v0.1.0`

Direction is from the MCU's point of view. "Pull" lists the resistor on the board; the chip's own pulls at reset are in the notes.

| Net | GPIO | Direction | Connection | Pull and divider | Notes |
|---|---|---|---|---|---|
| `GPIO0_BOOT` | 0 | in | SW1 to GND | R36 100 k to `+3V3` | Low at reset, together with GPIO46 low, enters the serial download mode. |
| `+3V3_SW_EN` | 1 | out | U8 enable | R8 100 k to GND | `+3V3_SW` is off while the pin is low or floating. |
| `IRIDIUM_EN` | 2 | out | U4 ON/OFF | R29 100 k to GND | High turns the modem on. |
| `IRIDIUM_RXI` | 3 | out | U4 DF_S_TX (modem input) | none | Strapping pin; the JTAG source setting is only read with the matching eFuse. |
| `IRIDIUM_TXO` | 4 | in | U4 DF_S_RX (modem output) | none | |
| `IRIDIUM_RING` | 5 | in | U4 DF_RI | none | |
| `IRIDIUM_AVAILABLE` | 6 | in | U4 NETWORK_AVAILABLE | none | |
| `IRIDIUM_PGOOD` | 7 | in | U4 SUPPLY_OUT, D3, Q7 gate | R42 22 k to GND | High while the modem's internal supply is up. Also selects the RF switch port. |
| `IRIDIUM_VDD_EN` | 8 | out | Q2 gate | R7 100 k to GND | High turns `IRIDIUM_VDD` on through Q2 and Q1. R47 and C36 slow Q1's gate for a soft start. |
| `SC_ADC` | 9 | analog in | `SC_VOUT` through R43 1 M, R44 200 k to GND | C35 100 nF | Pin voltage is one sixth of `SC_VOUT`. |
| `BAT_ADC` | 10 | analog in | `+BATT` through R18 1 M, R19 200 k to GND | C29 100 nF | Pin voltage is one sixth of `+BATT`. |
| `SC_HICHG` | 11 | out | U2 PROG through R9 15 k | R1 68 k from PROG to GND | Drive low for the high charge current, or leave high-impedance for the low one. Never drive high. |
| `VBUS_SENSE` | 12 | in | `VBUS` through R45 75 k, R46 100 k to GND | none | Pin voltage is four sevenths of `VBUS`. |
| `SC_PGOOD` | 13 | in | U2 PGOOD | R3 10 k to `SC_EN` | |
| `SC_EN` | 14 | out | U2 SHDN | R2 100 k to GND | High enables the supercap charger. |
| `MCU_32K_OUT`, `MCU_32K_IN` | 15, 16 | — | Y1 | C16, C17 6.8 pF to GND | 32.768 kHz crystal. |
| `LIPO_CHRG` | 17 | in | U5 CHRG, active low | R15 100 k to `+3V3` | |
| `LIPO_DONE` | 18 | in | U5 STDBY, active low | R16 100 k to `+3V3` | |
| `USBD-`, `USBD+` | 19, 20 | — | J1 and U9 ESD protection | none | Native USB. |
| `I2C1_SDA` | 38 | in/out | J5 pin 4 | R12 4.7 k to `J5_VCC` | The pull-up rail is off while `J5_PWR_EN_N` is high; keep the pin high-impedance or low then. |
| `GNSS_RXI` | 39 | out | U6 RXD | none | MTCK: its internal pull-up is on from reset and feeds current into U6 while `+3V3_SW` is off, so drive it low early in boot. |
| `J5_PWR_EN_N` | 40 | out | Q4 gate | R38 100 k to `+3V3` | Low powers J5 and D4. |
| `I2C1_SCL` | 41 | in/out | J5 pin 3 | R11 4.7 k to `J5_VCC` | The pull-up rail is off while `J5_PWR_EN_N` is high; keep the pin high-impedance or low then. |
| `GNSS_1PPS` | 42 | in | U6 TIMEPULSE | none | The receiver reads this line as SAFEBOOT_N at start-up, so no pull-down. |
| TP1 | 43 | out | Test point | none | UART0 TX. The boot ROM prints its log here. |
| TP2 | 44 | in | Test point | none | UART0 RX. |
| `LED_DATA` | 45 | out | D4 DIN through R40 330 Ω | none | Strapping pin: it must read low at reset for 3.3 V flash. D4 is powered from `J5_VCC`, so hold the pin low while J5 is off. |
| `GNSS_TXO` | 46 | in | U6 TXD | none | The internal pull-down at reset keeps the line low while U6 is off. Strapping pin, read together with GPIO0. |

Other connections of the SiP:

| Net | SiP pin | Connection |
|---|---|---|
| `MCU_EN` | 4 | SW2 to GND, R10 10 k to `+3V3`, C22 1 µF to GND |
| `MCU_RF` | 1 | L1 and AE1 |
| `+3V3` | 2, 3, 20, 46, 55, 56 | U3 output with C13, C20, C21, C23 |

GPIO21 is free and has an RTC function, GPIO33 to GPIO37 are bonded out on this SiP but not routed, and GPIO47 and GPIO48 are free but have neither an RTC function nor an ADC.

## Images

![top](https://ndoo.github.io/iridium-9603-esp32s3/top.png)
![bottom](https://ndoo.github.io/iridium-9603-esp32s3/bottom.png)

Rendered with [kicad-render](https://github.com/linalinn/kicad-render)

## Web views

The [project site](https://ndoo.github.io/iridium-9603-esp32s3/) is rebuilt for each published release and has an interactive BOM, a schematic and PCB viewer, and the schematic sheets as SVG.

## Libraries

### Iridium 9603 modem

The 9603 modem (U4) comes from the [Iridium modules KiCad library](https://github.com/ndoo/iridium-kicad-lib), release [v1.0.0](https://github.com/ndoo/iridium-kicad-lib/releases/tag/v1.0.0), which KiCad installs through its Plugin and Content Manager. It is not included in this repository, so install it before opening the project, in KiCad 10 or later:

1. Open the Plugin and Content Manager and click Manage.
2. Add the repository `https://ndoo.github.io/iridium-kicad-lib/repository.json`.
3. Select the "Iridium modules" repository, install either of its packages and click Apply Pending Changes.

Both packages provide the library `PCM_RF_Module_Iridium` that the project uses, and differ only in their 3D models. Each [release](https://github.com/ndoo/iridium-kicad-lib/releases) also has a zip of each package for manual installation, with instructions in its `INSTALL.txt`.

### Project libraries

The other project libraries are in `libs/` and load through the project's own library tables.

### Font

The schematic and board text use the [Raveo](https://github.com/jakubfoglar/raveo) font family. Install it system-wide before opening the project, otherwise KiCad substitutes another font and the text layout changes.
