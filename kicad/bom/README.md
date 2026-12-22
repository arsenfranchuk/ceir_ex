# Перелік компонентів (BOM) — Реакціометр на двох гравців

Сформовано за схемою [`reaction_meter.kicad_sch`](../reaction_meter.kicad_sch) та платою [`reaction_meter.kicad_pcb`](../reaction_meter.kicad_pcb) (розмір плати `165 × 112 мм`, 2 шари, 4 отвори M3 по кутах).

- Повний CSV: [`bom.csv`](bom.csv) · Експорт KiCad: [`bom_kicad.csv`](bom_kicad.csv)

| Позначення | Номінал / тип | Посадкове місце | К-сть |
| --- | --- | --- | :-: |
| `C_D1, C_D2, C_D3, C_D4, C_D5, C_D6, C_D7, C_D8, C_D9, C_S1, C_S2, C_S3, C_TR` | 100nF | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P2.50mm` | 13 |
| `C_B1` | 100uF | `Capacitor_THT:CP_Radial_D5.0mm_P2.50mm` | 1 |
| `C_CV` | 10nF | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P2.50mm` | 1 |
| `C_T` | 10uF | `Capacitor_THT:CP_Radial_D5.0mm_P2.50mm` | 1 |
| `C1, C2` | 22pF | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P2.50mm` | 2 |
| `D_R` | 1N4148 | `Diode_THT:D_DO-35_SOD27_P7.62mm_Horizontal` | 1 |
| `DS1, DS2, DS3` | 5611AS | `Display_7Segment:7SegmentLED_LTS6760_LTS6780` | 3 |
| `J1` | PWR_5V | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | 1 |
| `LED_B` | BLUE | `LED_THT:LED_D5.0mm` | 1 |
| `LED_GO` | GREEN | `LED_THT:LED_D5.0mm` | 1 |
| `LED_A` | RED | `LED_THT:LED_D5.0mm` | 1 |
| `R_S1P, R_S2P, R_S3P` | 100k | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | 3 |
| `R1` | 10M | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | 1 |
| `R_TR` | 10k | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | 1 |
| `R_R` | 180k | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | 1 |
| `R_S1S, R_S2S, R_S3S` | 1k | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | 3 |
| `RS1, RS2, RS3, RS4, RS5, RS6, RS7, RS8, RS9, RS10, RS11, RS12, RS13, RS14, RS15, RS16, RS17, RS18, RS19, RS20, RS21, R_GO, R_LA, R_LB` | 330 | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | 24 |
| `R2` | 330k | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | 1 |
| `R_T0` | 470k | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | 1 |
| `S2` | PLAYER_A | `Button_Switch_THT:SW_PUSH_6mm` | 1 |
| `S3` | PLAYER_B | `Button_Switch_THT:SW_PUSH_6mm` | 1 |
| `S1` | START | `Button_Switch_THT:SW_PUSH_6mm` | 1 |
| `U7, U8, U9` | CD40110BE | `Package_DIP:DIP-16_W7.62mm_Socket` | 3 |
| `U3, U4` | CD4013BE | `Package_DIP:DIP-14_W7.62mm_Socket` | 2 |
| `U1` | CD4060BE | `Package_DIP:DIP-16_W7.62mm_Socket` | 1 |
| `U2` | NE555 | `Package_DIP:DIP-8_W7.62mm_Socket` | 1 |
| `U6` | SN74HC08N | `Package_DIP:DIP-14_W7.62mm_Socket` | 1 |
| `U5` | SN74HC14N | `Package_DIP:DIP-14_W7.62mm_Socket` | 1 |
| `Y1` | 32.768kHz | `Crystal:Crystal_AT310_D3.0mm_L10.0mm_Horizontal` | 1 |
| `— (панельки під ІС)` | DIP-14 Socket (7.62 mm) | `THT DIP Socket, 2.54 mm pitch` | 4 |
| `— (панельки під ІС)` | DIP-16 Socket (7.62 mm) | `THT DIP Socket, 2.54 mm pitch` | 4 |
| `— (панельки під ІС)` | DIP-8 Socket (7.62 mm) | `THT DIP Socket, 2.54 mm pitch` | 1 |

**Усього позицій (включно з 9 панельками DIP):** 83 шт. (+ 4 монтажні отвори M3 `H1..H4` по кутах плати).
