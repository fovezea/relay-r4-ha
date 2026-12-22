# relay-R4-ha — Y3 board: Taobao parts shopping list

Board: **relay-R4-ha** (JLC order **Y3**, PCB only, 5 pcs, no SMT). All parts below are hand-soldered.
Quantities: **per board** (one board needs the list) and **for 5 boards** (the whole Y3 batch).


## Previously ordered from Taobao — re-order, don't reuse (checked 2026-12-22, order history)

The main OpenTherm components order is **ruizhilk旗舰店**, order **5127977161001356009** (2026-12-18). From that shop you can re-order the exact same items (bought 2026-12-18):

| Ordered item | Qty bought | Used for on relay board |
|---|---:|---|
| 1N4148W SOD-123 (50个) | 50 | **D1** ✅ |
| 0805-普绿 (green) LED (100个) | 100 | **LED1** ✅ (only green — no red LED in that order) |
| 单排母 1×8P 2.54 mm, 塑高5.0 mm (10个) | 10 | **J1, J2** ✅ |
| WJ500V-5.08-3P screw terminal (5个) | 5 | **J3, J4** ✅ |
| WJ500V-5.08-2P screw terminal (5个) ×2 | 10 | **J5** ✅ |
| 1×8P 2.54 mm single-row male pin header (50个) | 50 | SuperMini pins ✅ (module came unsoldered) |

Also already bought, from other shops:

- **奇乐信旗舰店** — 1206 resistor book, 170 values × 25 pcs, 1% — covers **R1 1k ×3, R2 10k ×1, R5 330 Ω ×1** ✅
- **佳仕通数码专营店** (2026-12-21) — **5× ESP32-C3 SuperMini, 升级款 (未焊接)** ✅ (solder the pins yourself)

### Re-order links — exact listings from your order history (no search needed)

These are the same listings and options you bought on 2026-12-18 from **ruizhilk旗舰店** (order 5127977161001356009):

| Y3 use | Re-order listing | Option to select |
|---|---|---|
| D1 | [1N4148W SOD-123](https://item.taobao.com/item.htm?id=604339213300) | 1N4148W SOD-123（50个） |
| LED1 | [贴片LED 0805](https://item.taobao.com/item.htm?id=619960357047) | 0805-普绿 (100个) |
| J1, J2 | [2.54 mm 1×8 排母](https://item.taobao.com/item.htm?id=832649834498) | 单排母 1*8P 2.54mm塑高5.0 (10个) |
| J3, J4 | [WJ500V-5.08 接线端子](https://item.taobao.com/item.htm?id=991957341359) | WJ500V-5.08-3P（5个） |
| J5 | [WJ500V-5.08 接线端子](https://item.taobao.com/item.htm?id=991957341359) | WJ500V-5.08-2P（5个） |
| SuperMini pins | [2.54 mm 单排针](https://item.taobao.com/item.htm?id=643420150282) | 1X8P 2.54mm单排/铜针 (50个) |

Other shops:

- [1206 resistor book](https://item.taobao.com/item.htm?id=597062788737) — 奇乐信旗舰店 — option `1206电阻本（170种各25个）1%精度` → R1–R5
- [ESP32-C3 SuperMini](https://item.taobao.com/item.htm?id=1103673639199) — 佳仕通数码专营店 — option `ESP32-C3开发板SuperMini-升级款(未焊接)` → the module
- LED2: the same [0805 LED listing](https://item.taobao.com/item.htm?id=619960357047) has other colours — select **`0805-红色`** (last order was 普绿 only).
- ruizhilk flagship store: <https://shop204101868.taobao.com/category.htm>

### Still to buy (not found in the order history)
- ❌ **K1 — SRD-05VDC-SL-C** 5 V relay
- ❌ **Q1 — BC817 NPN SOT-23** (the BC858A you have from OpenTherm is PNP — wrong type)
- ❌ **LED2 — red/amber 0805** (the 0805 LEDs bought were green only)

Stock check for all 5 relay boards: the 3P terminals bought were only 5 pcs → needs 10; one OpenTherm board also uses 1×3P + 2×2P + 2×1×8 sockets + 4× 1N4148W + 2× green 0805. One relay board needs 2×3P, 1×2P, 2× sockets, 1× diode, 1× green LED. So after an OpenTherm build you have enough for ~1–2 relay boards; for all 5 add **~6× 3P 5.08 mm terminals** (and maybe 2× 1×8 sockets / more diodes, LEDs).

| # | Ref | Part | Spec / package | Qty/board | Qty for 5 boards | Suggested buy | Taobao search keyword |
|---:|---|---|---|---:|---:|---:|---|
| 1 | K1 | 5 V relay, SPDT Form C | SRD-05VDC-SL-C · 5 V DC coil · 5 pins (COM/NO/NC) · 10 A 250 VAC | 1 | 5 | 5–6 | [`SRD-05VDC-SL-C 5V 继电器`](https://s.taobao.com/search?q=SRD-05VDC-SL-C+5V+%E7%BB%A7%E7%94%B5%E5%99%A8) |
| 2 | Q1 | NPN transistor | BC817 · NPN · SOT-23 (BC817-40/-25/-16 all fine) | 1 | 5 | 20 | [`BC817 SOT-23 贴片三极管 NPN`](https://s.taobao.com/search?q=BC817+SOT-23+%E8%B4%B4%E7%89%87%E4%B8%89%E6%9E%81%E7%AE%A1+NPN) |
| 3 | D1 | Switching diode | 1N4148W · SOD-123 · 150 mA, 75 V+ | 1 | 5 | 20 | [`1N4148W SOD-123 贴片二极管`](https://s.taobao.com/search?q=1N4148W+SOD-123+%E8%B4%B4%E7%89%87%E4%BA%8C%E6%9E%81%E7%AE%A1) |
| 4 | R1, R3, R4 | Resistor 1 kΩ | 1 kΩ · ±1% · 1/4 W · 1206 | 3 | 15 | 100 | [`1206 贴片电阻 1K 1%`](https://s.taobao.com/search?q=1206+%E8%B4%B4%E7%89%87%E7%94%B5%E9%98%BB+1K+1%25) |
| 5 | R2 | Resistor 10 kΩ | 10 kΩ · ±1% · 1/4 W · 1206 | 1 | 5 | 50 | [`1206 贴片电阻 10K 1%`](https://s.taobao.com/search?q=1206+%E8%B4%B4%E7%89%87%E7%94%B5%E9%98%BB+10K+1%25) |
| 6 | R5 | Resistor 330 Ω | 330 Ω · ±1% · 1/4 W · 1206 | 1 | 5 | 50 | [`1206 贴片电阻 330R 1%`](https://s.taobao.com/search?q=1206+%E8%B4%B4%E7%89%87%E7%94%B5%E9%98%BB+330R+1%25) |
| 7 | LED1 | Green LED | Green · 0805 · SMD LED | 1 | 5 | 20 | [`0805 贴片LED 绿色`](https://s.taobao.com/search?q=0805+%E8%B4%B4%E7%89%87LED+%E7%BB%BF%E8%89%B2) |
| 8 | LED2 | Red LED | Red (amber also OK) · 0805 · SMD LED | 1 | 5 | 20 | [`0805 贴片LED 红色`](https://s.taobao.com/search?q=0805+%E8%B4%B4%E7%89%87LED+%E7%BA%A2%E8%89%B2) |
| 9 | J1, J2 | Female header socket 1×8 | 1×8 · 2.54 mm pitch · straight THT · single row female socket | 2 | 10 | 20 | [`2.54mm 1*8P 排母 直插 单排`](https://s.taobao.com/search?q=2.54mm+1%2A8P+%E6%8E%92%E6%AF%8D+%E7%9B%B4%E6%8F%92+%E5%8D%95%E6%8E%92) |
| 10 | J3, J4 | Screw terminal 3P | 3-pin · 5.08 mm pitch · straight THT · green screw terminal · 1.3 mm holes | 2 | 10 | 12 | [`5.08mm 3P 接线端子 螺钉式 KF301 绿色`](https://s.taobao.com/search?q=5.08mm+3P+%E6%8E%A5%E7%BA%BF%E7%AB%AF%E5%AD%90+%E8%9E%BA%E9%92%89%E5%BC%8F+KF301+%E7%BB%BF%E8%89%B2) |
| 11 | J5 | Screw terminal 2P | 2-pin · 5.08 mm pitch · straight THT · green screw terminal · 1.3 mm holes | 1 | 5 | 8 | [`5.08mm 2P 接线端子 螺钉式 KF301 绿色`](https://s.taobao.com/search?q=5.08mm+2P+%E6%8E%A5%E7%BA%BF%E7%AB%AF%E5%AD%90+%E8%9E%BA%E9%92%89%E5%BC%8F+KF301+%E7%BB%BF%E8%89%B2) |
| 12 | — (not in BOM) | ESP32-C3 SuperMini board | ESP32-C3 SuperMini development board (the same one the OpenTherm shield used) | 1 | 5 | only if needed | [`ESP32-C3 SuperMini 开发板`](https://s.taobao.com/search?q=ESP32-C3+SuperMini+%E5%BC%80%E5%8F%91%E6%9D%BF) |
| 13 | MH1–MH4 | M3 mounting hardware | M3 screws + nuts (e.g. M3×6) + washers / nylon standoffs | 4 | 20 | 20 sets | [`M3 螺丝 螺母 平垫 套装 M3*6`](https://s.taobao.com/search?q=M3+%E8%9E%BA%E4%B8%9D+%E8%9E%BA%E6%AF%8D+%E5%B9%B3%E5%9E%AB+%E5%A5%97%E8%A3%85+M3%2A6) |
| 14 | optional | Male pin header 1×8 | 1×8 · 2.54 mm male pin header, straight | — | — | 10–20 | [`2.54mm 1*8P 排针 直针`](https://s.taobao.com/search?q=2.54mm+1%2A8P+%E6%8E%92%E9%92%88+%E7%9B%B4%E9%92%88) |

## Watch out — the mistakes that cost a re-buy

- **D1: buy by package — SOD-123.** The board footprint is `D_SOD-123`; the usual SOD-123 part number is **1N4148W** (150 mA, 75 V+). The schematic/BOM value still says `1N4148WS`, but that number is normally the smaller SOD-323 part — do not accept SOD-323. Check the listing/photo says **SOD-123** (some sellers use the WS spelling loosely).
- **Q1 must be NPN BC817 (SOT-23).** The old OpenTherm board's BC858A is PNP — do not use it here.
- **K1 must be 5 V coil + 5-pin SPDT Form C**: `SRD-05VDC-SL-C` (SANYOU or Songle). Do not buy the 12 V version, nor the 4-pin SPST (Form A / `-SL-A`) variant.
- **Terminal blocks: 5.08 mm pitch, not 5.0 mm.** J3 & J4 = 3P (2 per board), J5 = 2P (1 per board). Generic KF301-5.08 is fine; Phoenix MKDS 1,5/…-5,08 is the footprint original. Board holes are 1.3 mm.
- **Resistors are 1206**, not 0805: 1 kΩ ×3, 10 kΩ ×1, 330 Ω ×1 per board.
- **LEDs are 0805**: LED1 = green (relay ON), LED2 = red (status/pairing; amber also OK).
- **J1/J2 are 1×8 2.54 mm female sockets (排母) — 2 per board.** Straight (vertical), not right-angle; not male pins.
- **ESP32-C3 SuperMini is not in the PCB BOM** — reuse your existing module. If the module has no pins fitted, add 2× 1×8 male pin headers.
- **M3 mounting hardware is optional** — four 3.2 mm NPTH holes, M3 screws/nuts/standoffs.

## Quick copy list (keywords only)

```
SRD-05VDC-SL-C 5V 继电器
BC817 SOT-23 贴片三极管 NPN
1N4148W SOD-123 贴片二极管
1206 贴片电阻 1K 1%
1206 贴片电阻 10K 1%
1206 贴片电阻 330R 1%
0805 贴片LED 绿色
0805 贴片LED 红色
2.54mm 1*8P 排母 直插 单排
5.08mm 3P 接线端子 螺钉式 KF301 绿色
5.08mm 2P 接线端子 螺钉式 KF301 绿色
ESP32-C3 SuperMini 开发板
M3 螺丝 螺母 平垫 套装 M3*6
2.54mm 1*8P 排针 直针
```

## Optional external panel LED (J4)

A separate 5 mm through-hole LED (2–3 V, red/green) + 2 wires can go to J4: anode → J4.1, cathode → J4.2; it lights when the relay is ON (R5 330 Ω is already on the board). Not required for the board to work.

---

Search links use `https://s.taobao.com/search?q=<keyword>`. Keywords also in `relay-r4-ha-taobao-bom.csv`.
