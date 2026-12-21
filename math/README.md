# Математика цифрової логіки та розрахунки (Етап 1)

Проєкт: **Реакціометр на двох гравців 0–999 мс** (Тема 4, 9 мікросхем без мікроконтролера).

## Зміст розділу

1. **[`digital_logic.md`](digital_logic.md)** — Таблиці істинності, карти Карно, мінімізовані булеві формули (`SN74HC08N`, `SN74HC14N`), характеристичні рівняння тригерів `CD4013BE`, граф і таблиця переходів автомата (взаємне блокування + фальстарт), перенос каскаду `3 × CD40110BE` та аналіз майже одночасного натискання.
2. **[`timing_and_power.md`](timing_and_power.md)** — Розрахунок частоти `1024 Гц` і похибки `+2.4%` (`32 768 Гц + CD4060BE`), розрахунок випадкової затримки `NE555 + U4B` (принцип «кубика» `1.73 с / 5.16 с`), розрахунок RC-антибрязкоту з тригером Шмітта `SN74HC14N` та розрахунок струму споживання для ліміту ЛБЖ ($\le 400\text{ мА}$).

## Зведена таблиця ключових параметрів

| Вузол | Мікросхеми / елементи | Ключова формула / значення | Перевірка в симуляторі |
| --- | --- | --- | --- |
| Тактовий генератор | Кварц 32 768 Гц + `U1 CD4060BE` (`Q5`) | $f = 1024\text{ Гц}$, $T = 0.9766\text{ мс}$, $\delta = +2.4\%$ | [`../sim/CD4060.dig`](../sim/CD4060.dig) |
| Випадкова затримка («кубик») | `U1 (Q8=128 Гц)` + `U4B CD4013` + `U2 NE555` + `1N4148` | $T_0 \approx 5.16\text{ с}$ (`RND=0`), $T_1 \approx 1.73\text{ с}$ (`RND=1`) | [`../sim/falstad_ne555_delay.txt`](../sim/falstad_ne555_delay.txt) |
| Антибрязкіт кнопок | `R_p = 100 кОм`, `R_s = 1 кОм`, `C = 100 нФ` + `U5 SN74HC14N` | $t_{\text{press}} \approx 0.13\text{ мс}$, $t_{\text{rel}} \approx 6.5\text{ мс}$ | [`../sim/falstad_debounce.txt`](../sim/falstad_debounce.txt) |
| Логіка керування | `U6 SN74HC08N` (4 × AND) | $\text{CLK\_GATED} = \text{CLK\_1K} \cdot Q_{\text{GO}} \cdot \overline{Q_A} \cdot \overline{Q_B}$ | [`../sim/control_logic.dig`](../sim/control_logic.dig) |
| Блокування і фальстарт | `U3 CD4013 #1` + `U4A CD4013 #2` | $D_A = \overline{Q_B}$, $D_B = \overline{Q_A}$, $D_{\text{GO}} = \overline{Q_A}\cdot\overline{Q_B}$ | [`../sim/lockout_fsm.dig`](../sim/lockout_fsm.dig) |
| Лічильник 0–999 мс | `U7..U9 (3 × CD40110BE)` + `3 × 7-seg (CC)` | $\overline{\text{CO}} = \overline{Q_3 \cdot Q_0 \cdot \overline{\text{CK}_u}}$ | [`../sim/reaction_meter.dig`](../sim/reaction_meter.dig) |
| Живлення 5 В | ЛБЖ 5,0 В, `24 × 330 Ом` | $I_{\max} \approx 228\text{ мА}$ (`888` + 2 LED) → ліміт **300 мА** | — |
