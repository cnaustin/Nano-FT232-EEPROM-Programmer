# Nano-FT232-EEPROM-Programmer

Modular breadboard programmer and swappable ZIF carrier board for **AT28C256 (32KB) parallel EEPROMs**, built with an **Arduino Nano (FT232RL)**, two daisy-chained **74HC595** shift registers, and a native **Windows C CLI uploader** (`flash_eeprom.exe`) for **Ben Eater's 6502 computer**.

![Modular 3-Board Architecture](docs/images/3-board-architecture.png)

---

## 1. Bill of Materials (BOM)

### 1.1 Nano Programmer Board
* `1×` Full-Size Solderless Breadboard (830 tie-points)
* `1×` Arduino Nano (with genuine **FT232RL** USB-to-Serial chip)
* `2×` `74HC595` 8-Bit Shift Registers (16-pin DIP)
* `2×` `0.1 µF` (104) Ceramic Decoupling Capacitors (across `VCC` Pin 16 and `GND` Pin 8 of each `74HC595`)
* `2×` 14-Pin Male Header Strips (2.54 mm / 0.1" pitch)
* `2×` 14-Pin Female-to-Female DuPont Ribbon Cables (≤ 6 inches / 15 cm)
* `1×` Mini-USB Data Cable
* `~25–30×` Solid-Core 22 AWG Jumper Wires

### 1.2 Dedicated EEPROM Carrier Board
* `1×` Half-Size Solderless Breadboard (400 tie-points)
* `1×` `AT28C256` Parallel EEPROM (32KB, 28-pin wide DIP)
* `1×` 28-Pin Wide (0.6" / 15.24 mm pitch) ZIF Socket
* `1×` 28-Pin Wide (0.6") Machined-Pin (Round-Pin) DIP Socket *(recommended under ZIF socket)*
* `1×` `0.1 µF` (104) Ceramic Decoupling Capacitor (across ZIF Pin 28 `VCC` and Pin 14 `GND`)
* `1×` `10 kΩ` Resistor, 1/4 W (pull-up between ZIF Pin 27 `/WE` and Pin 28 `VCC`)
* `2×` 14-Pin Male Header Strips (outer columns alongside ZIF Pins 1–14 and Pins 28–15)

---

## 2. Wiring Reference

![AT28C256 ZIF Carrier Board Wiring](docs/images/eeprom-carrier-zif.png)

### 2.1 Nano to Shift Registers (`74HC595` #1 & #2)
* Tie `VCC` (Pin 16) and `/SRCLR` (Pin 10) to `+5V` on both chips; tie `GND` (Pin 8) and `/OE` (Pin 13) to `GND` on both chips.
* **Nano `D2`** $\rightarrow$ 1st `74HC595` Pin 14 (`SER`) | **Nano `D3`** $\rightarrow$ both Pin 11 (`SRCLK`) | **Nano `D4`** $\rightarrow$ both Pin 12 (`RCLK`) | **1st Pin 9 (`QH'`)** $\rightarrow$ 2nd Pin 14 (`SER`).

![Nano Programmer Board Wiring](docs/images/nano-programmer-wiring.png)

### 2.2 Left 14-Pin Header (ZIF / AT28C256 Pins 1–14)

| Header Pin | ZIF Pin | Signal | Nano Programmer Board | 6502 Computer Board |
| :---: | :---: | :--- | :--- | :--- |
| **1** | Pin 1 | **`A14`** | 2nd `74HC595` Pin 6 (`Q6`) | 6502 Pin 24 (`A14`) |
| **2** | Pin 2 | **`A12`** | 2nd `74HC595` Pin 4 (`Q4`) | 6502 Pin 22 (`A12`) |
| **3** | Pin 3 | **`A7`** | 1st `74HC595` Pin 7 (`Q7`) | 6502 Pin 16 (`A7`) |
| **4** | Pin 4 | **`A6`** | 1st `74HC595` Pin 6 (`Q6`) | 6502 Pin 15 (`A6`) |
| **5** | Pin 5 | **`A5`** | 1st `74HC595` Pin 5 (`Q5`) | 6502 Pin 14 (`A5`) |
| **6** | Pin 6 | **`A4`** | 1st `74HC595` Pin 4 (`Q4`) | 6502 Pin 13 (`A4`) |
| **7** | Pin 7 | **`A3`** | 1st `74HC595` Pin 3 (`Q3`) | 6502 Pin 12 (`A3`) |
| **8** | Pin 8 | **`A2`** | 1st `74HC595` Pin 2 (`Q2`) | 6502 Pin 11 (`A2`) |
| **9** | Pin 9 | **`A1`** | 1st `74HC595` Pin 1 (`Q1`) | 6502 Pin 10 (`A1`) |
| **10** | Pin 10 | **`A0`** | 1st `74HC595` Pin 15 (`Q0`) | 6502 Pin 9 (`A0`) |
| **11** | Pin 11 | **`D0`** | Nano `D5` | 6502 Pin 33 (`D0`) |
| **12** | Pin 12 | **`D1`** | Nano `D6` | 6502 Pin 32 (`D1`) |
| **13** | Pin 13 | **`D2`** | Nano `D7` | 6502 Pin 31 (`D2`) |
| **14** | Pin 14 | **`GND`** | Programmer `GND` rail | 6502 `GND` rail |

### 2.3 Right 14-Pin Header (ZIF / AT28C256 Pins 28–15)

| Header Pin | ZIF Pin | Signal | Nano Programmer Board | 6502 Computer Board |
| :---: | :---: | :--- | :--- | :--- |
| **1** | Pin 28 | **`VCC` (`+5V`)** | Programmer `+5V` rail | 6502 `+5V` rail |
| **2** | Pin 27 | **`/WE`** | Nano `A2` | Unconnected *(held high by `10 kΩ`)* |
| **3** | Pin 26 | **`A13`** | 2nd `74HC595` Pin 5 (`Q5`) | 6502 Pin 23 (`A13`) |
| **4** | Pin 25 | **`A8`** | 2nd `74HC595` Pin 15 (`Q0`) | 6502 Pin 17 (`A8`) |
| **5** | Pin 24 | **`A9`** | 2nd `74HC595` Pin 1 (`Q1`) | 6502 Pin 18 (`A9`) |
| **6** | Pin 23 | **`A11`** | 2nd `74HC595` Pin 3 (`Q3`) | 6502 Pin 20 (`A11`) |
| **7** | Pin 22 | **`/OE`** | Nano `A1` | 6502 `GND` rail *(or `PHI2` gate)* |
| **8** | Pin 21 | **`A10`** | 2nd `74HC595` Pin 2 (`Q2`) | 6502 Pin 19 (`A10`) |
| **9** | Pin 20 | **`/CE`** | Nano `A0` | `74HC00` NAND Pin 11 *(inverted `A15`)* |
| **10** | Pin 19 | **`D7`** | Nano `D12` | 6502 Pin 26 (`D7`) |
| **11** | Pin 18 | **`D6`** | Nano `D11` | 6502 Pin 27 (`D6`) |
| **12** | Pin 17 | **`D5`** | Nano `D10` | 6502 Pin 28 (`D5`) |
| **13** | Pin 16 | **`D4`** | Nano `D9` | 6502 Pin 29 (`D4`) |
| **14** | Pin 15 | **`D3`** | Nano `D8` | 6502 Pin 30 (`D3`) |

---

## 3. Build & Usage

> **Work in Progress...**

## 4. Troubleshooting Checklist

> **Work in Progress...**

