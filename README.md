<div align="center">

<img src="https://raw.githubusercontent.com/OnlyLej/rfid-attendance-portal/main/app/icon.svg" alt="RFID Attendance icon" width="120" />

# 🔌 RIDAPCB v2

### ESP32 RFID Attendance System board

![Revision](https://img.shields.io/badge/revision-v2-0ea5e9?style=for-the-badge)
![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Layers](https://img.shields.io/badge/layers-2-16a34a?style=for-the-badge)
![Size](https://img.shields.io/badge/size-99%20x%2099%20mm-8b5cf6?style=for-the-badge)
![Last commit](https://img.shields.io/github/last-commit/OnlyLej/rfid-attendance-pcb?style=for-the-badge)

<img src="pcb.jpg" alt="RIDAPCB v2 board render" width="600" />

</div>

> [!CAUTION]
> **Do not connect the GND side of the power switch (SW2 pin 3, the right pin in the image).** It caused a short and burned the circuit in testing. Leave it unconnected and use only the other two pins.

> [!WARNING]
> **J5 silkscreen is wrong on v2.** Pins labelled **20, 21, 22** are actually **GPIO 4, 16, 17**. GPIO 4 is also the RFID reset line.

> [!CAUTION]
> Li-ion/LiPo batteries can catch fire. Check **B+ / B-** polarity before plugging in.

## 🧱 Parts

| Ref | Part | Connection |
|---|---|---|
| U1 | ESP32 Dev Kit (30-pin) | |
| J4 | RC522 RFID reader | SS 5, SCK 18, MOSI 23, MISO 19, RST 4 |
| J1 | SD card module | MISO 26, MOSI 25, SCK 14, CS 27 |
| J2 | DS3231 RTC | SDA 21, SCL 22 |
| J3 | OLED | pin order: SDA, SCL, 3.3V, GND |
| BZ1 | Buzzer | GPIO 12 |
| D1 / D2 | Red / Green LED, with R1 / R2 | GPIO 15 / 2 |
| D3 | Power LED, with R3 | 3.3V |
| SW1 | Function button | GPIO 13 |
| SW2 | Power switch | Battery output to J7 |
| J7 | 3-pin power stage | IN, 3.3V OUT, GND |
| TP1 | 1A charger module | |
| J6 | Battery | B+ / B- |
| J5 | Expansion | GND, 3.3V, VIN, GPIO 4, 16, 17, 32, 33 |
| C1 to C5 | Capacitors | C1 on VIN |

**Test pads:** 3.3V, GND, VIN, RX, TX

> [!IMPORTANT]
> Check your OLED's pin order before plugging it into J3. Many modules use GND, VCC, SCL, SDA instead.

## 🏭 Fabrication

2 layers, 1.6 mm, 99.11 x 99.11 mm. Upload the Gerber and drill files as a ZIP to your PCB fab.

## 🧩 The Ecosystem

[![Portal](https://img.shields.io/badge/repo-Web_Portal-000000?style=for-the-badge&logo=nextdotjs)](https://github.com/OnlyLej/rfid-attendance-portal)
[![API](https://img.shields.io/badge/repo-API-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com/OnlyLej/ridap-api)
[![PCB](https://img.shields.io/badge/you_are_here-PCB-16a34a?style=for-the-badge&logo=kicad&logoColor=white)](https://github.com/OnlyLej/rfid-attendance-pcb)
[![ESP32](https://img.shields.io/badge/repo-ESP32-e7352c?style=for-the-badge&logo=espressif&logoColor=white)](https://github.com/OnlyLej/rfid-attendance-esp)
[![Bot](https://img.shields.io/badge/archived-Messenger_Bot-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com/OnlyLej/rfid-attendance-cf-workers)
[![Script](https://img.shields.io/badge/archived-Apps_Script-4285F4?style=for-the-badge&logo=googleappsscript&logoColor=white)](https://github.com/OnlyLej/rfid-attendance-gs)

---

Designed and made by **Lejel**
