# MP3 Business Card

A credit-card-sized MP3 player built on a custom PCB, powered by a Raspberry Pi **RP2354A** microcontroller. It decodes MP3 audio in software, outputs stereo audio through a 16-bit DAC to a 3.5mm headphone jack, and includes a 0.96" color LCD display for the album art and menu, microSD card slot, and USB-C LiPo charging.

Read [JOURNAL.md](https://github.com/toyJig/AeroBlinker/blob/main/JOURNAL.md) for the logged process!
JLCPCB BOM is located [here](https://github.com/toyJig/MP3-Business-Card/blob/main/electronics/jlcpcb/production_files/BOM-Mp3-Business-Card.csv)!

View the PCB Here:

[![View PCB on KiCanvas](https://hack.club/pcb-badge)]([https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FtoyJig%2FAeroBlinker](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FtoyJig%2FMP3-Business-Card%2Ftree%2Fmain%2Felectronics))


<img width="736" height="422" alt="image" src="https://github.com/user-attachments/assets/e705178d-bc65-45eb-a35b-b0751d882402" />

<img width="496" height="328" alt="image" src="https://github.com/user-attachments/assets/2f96593c-0381-4872-b9e6-139e2d1f749d" />
<img width="496" height="300" alt="image" src="https://github.com/user-attachments/assets/3b075d6f-87d3-455d-a942-2e582c54ad66" />


## Why I Made It

I started this project to learn PCB design and embedded electronics more in-depth. I had a career fair coming up and had seen people online with interactive custom-PCB business cards, so I wanted to make one that actually plays music.

Originally, I wanted to power it with a coin cell battery so it could stay paper-thin. After looking into a bunch of coin cells and small batteries, I realized their max current draw and mAh capacity just aren't enough to run an RP2040/RP2354, an LCD, and audio output. LiPo coin cells looked promising, but they were out of my budget, so a standard LiPo pouch it is. Between that and the assembly fees, it's definitely not cheap enough to hand out to random recruiters, but I still wanted to finish it properly for my roommate who wanted to see it done (an mp3 enthusiast).


## How It Works

1. **Audio Decoding & Output:** The **RP2354A** (dual Cortex-M33 @ 150 MHz) decodes MP3 frames in software using the Helix MP3 decoder with fixed-point math so stereo playback stays smooth without lagging. Decoded PCM samples are pushed over I2S (via PIO/DMA) to an **PT8211-S** dual 16-bit DAC, which drives a **PJ-313D** 3.5mm stereo headphone jack.
2. **Power & Charging:** A **USB-C** port (`J2`) feeds a **BQ24075** Li-Ion/LiPo charger IC with power-path management (preventing trickle-charging damage) and ESD protection (**USBLC6-2SC6**). A **TPS7A2033** low-noise LDO regulates the rail down to a clean 3.3V for the MCU, DAC, and display.
3. **Storage & UI:** A **0.96" ST7735 SPI TFT LCD** (`U5`) shows playback/UI info, a **microSD slot** (`Card1`) holds audio files, and **7 tactile switches** (`SW1`–`SW7`) handle reset and playback/volume controls.


## Features & Roadmap

| Feature | Status | Notes |
| :--- | :--- | :--- |
| Embedded MP3 playback (Helix decoder) | Implemented | Fixed-point math for smooth stereo playback |
| Dual-channel 12-bit SPI DAC output (PIO) | Implemented | Drives 3.5mm stereo jack via `MCP4822` in code right now for irl prototype. Switching to `PT8211-S` 16-bit I2S in code soon. |
| USB-C LiPo charging & power-path | Implemented | `BQ24075` + `TPS7A2033` 3.3V LDO |
| Physical playback/volume buttons | Hardware Ready / Partial SW | Volume up wired in firmware; full UI mapping WIP |
| 0.96" TFT LCD UI (`HS096T01H13`) | To Be Implemented | Hardware wired over SPI; display driver & UI pending |
| microSD card MP3 browsing (`TF-110`) | To Be Implemented | Currently plays embedded MP3 binary; FATFS/SD reading next |


## Part Motivation

- **RP2354A (`U3`):** Chosen for its 150 MHz Cortex-M33 cores, PIO state machines (great for driving the DAC cleanly), and built-in flash in a compact QFN-60 package.
- **0.96" TFT LCD (`U5` - `HS096T01H13`):** Gives the card a proper mini-player feel with track info and visuals instead of just blinking LEDs. I wanted to reduce power consumption and looked into OLED and E-ink but they're too expensive for me. The screen needed to be small enough to fit on a small credit card while leaving enough room for decoration and other info.
- **microSD Slot (`Card1` - `TF-110`):** Internal flash can only hold ~one short, compressed embedded clip. microSD slot lets anyone swap out an actual music library without reflashing/being a programmer.
- **PT8211-S DAC (`U6`):** A 16-bit I2S DAC for higher quality audio than the original 12-bit one. 
- **BQ24075 (`U2`) + TPS7A2033 (`U4`):** Proper power-path charging so you can play while plugged in without damaging the LiPo, paired with a low-noise LDO to be able to use more of the battery without dropping below a brown-out voltage level.


## Bill of Materials (BOM)

Prices are based on LCSC / JLCPCB unit pricing (1+ qty) for a single board, plus JLCPCB **Standard** PCBA fees.

| Component | Designators | Qty | Unit Price | Subtotal | Link |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **RP2354A** (MCU, QFN-60) | `U3` | 1 | $1.26 | $1.26 | [LCSC C41378174](https://www.lcsc.com/product-detail/C41378174.html) |
| **HS096T01H13** (0.96" 80x160 SPI TFT LCD) | `U5` | 1 | $1.65 | $1.65 | [LCSC C18198246](https://www.lcsc.com/product-detail/C18198246.html) |
| **MCP4822-E/SN** (Dual 12-bit SPI DAC, SOIC-8) | `U6` | 1 | $2.43 | $2.43 | [LCSC C92004](https://www.lcsc.com/product-detail/Digital-To-Analog-Converters-DACs_PT8211-S_C92004.html) |
| **BQ24075RGTR** (LiPo Charger + Power-Path) | `U2` | 1 | $1.03 | $1.03 | [LCSC C15464](https://www.lcsc.com/product-detail/C15464.html) |
| **TPS7A2033PDBVR** (3.3V 300mA LDO, SOT-23-5) | `U4` | 1 | $0.25 | $0.25 | [LCSC C2862740](https://www.lcsc.com/product-detail/C2862740.html) |
| **USBLC6-2SC6** (USB ESD Protection, SOT-23-6) | `U1` | 1 | $0.08 | $0.08 | [LCSC C2827654](https://www.lcsc.com/product-detail/C2827654.html) |
| **TF-110** (microSD Card Slot, SMD) | `Card1` | 1 | $0.25 | $0.25 | [LCSC C266613](https://www.lcsc.com/product-detail/C266613.html) |
| **PJ-313D** (3.5mm Stereo Audio Jack, SMD) | `Audio1` | 1 | $0.18 | $0.18 | [LCSC C95463](https://www.lcsc.com/product-detail/C95463.html) |
| **USB4105-GF-A** (USB-C 2.0 Receptacle, 16P) | `J2` | 1 | $0.45 | $0.45 | [LCSC C3025063](https://www.lcsc.com/product-detail/C3025063.html) |
| **X322512MSB4SI** (12MHz Crystal, SMD 3225) | `Y1` | 1 | $0.12 | $0.12 | [LCSC C9002](https://www.lcsc.com/product-detail/C9002.html) |
| **Tactile Switches** (6x `TS-1187A`, 1x `TS-1088`) | `SW1`–`SW7` | 7 | ~$0.05 | $0.35 | [C318884](https://www.lcsc.com/product-detail/C318884.html) / [C720477](https://www.lcsc.com/product-detail/C720477.html) |
| **Passives Parts** (Resistors: 33Ω, 220Ω, 1kΩ, 1.5kΩ, 1.8kΩ, 5.1kΩ, 10kΩ; Capacitors: 30pF, 100nF, 1µF, 4.7µF, 47µF; Inductor: 3.3µH; MOSFETs: `AO3400A`, `AO3401A`; Green LED) | `R1`–`R22`, `C1`–`C27`, `L1`, `Q1`, `Q2`, `D3` | 52 | ~$0.02 avg | ~$1.00 | LCSC Basic/Extended |
| **1S LiPo** battery with PCM protection | | 4 | $4.90 | $19.60 | [Amazon](https://a.co/d/0fA07hMU) |
| **JLCPCB Standard Assembly & Fees** (Standard PCBA setup ~$3.00/unique extended part; *the LCD screen `U5` forced Standard assembly instead of Economic*) | — | 1 order | $81/order ($3 per part for standard assembly) + ~$15/bd | $96.00 (1 board) | [JLCPCB PCBA](https://jlcpcb.com/pcb-assembly) |
| **Total** | | | | $124.65
