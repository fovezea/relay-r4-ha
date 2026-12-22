# OpenTherm Master Interface for ESP32-C3

A small, isolated **OpenTherm master** interface board (schematic + PCB) for an
ESP32-C3 running ESPHome, to control an OpenTherm boiler from Home Assistant.

The circuit is the proven **Ihor Melnyk OpenTherm Adapter** topology — the same
design ESPHome documents as a supported OpenTherm hardware bridge. It is a
standalone adapter: the ESP32-C3 connects to it with a 6-pin header.

Target boiler for this build: **Viessmann Vitodens 050-W** (OpenTherm-capable;
set the boiler's heating-mode parameter to **14 = OpenTherm**, see below).

> This board acts as the OpenTherm **master** (thermostat). It **replaces** an
> existing wall thermostat. It is not a gateway and cannot be used in parallel
> with an existing OpenTherm thermostat.

---

## Files

| File | Description |
|---|---|
| `opentherm-master.kicad_sch` | KiCad schematic |
| `opentherm-master.kicad_pcb` | KiCad PCB, routed (2-layer) |
| `opentherm-master.kicad_pro` | KiCad project (net classes: 0.27 mm clearance, 0.25 mm tracks) |
| `opentherm-master-gerber.zip` | Gerbers + drill file (ready to fabricate) |
| `gerber/` | Unzipped Gerber/drill files |
| `opentherm-master-schematic.pdf` | Schematic PDF |
| `opentherm-master-board.pdf` | PCB drawing PDF (F.Cu/B.Cu/silk/outline) |
| `opentherm-master-positions.csv` | Pick-and-place coordinates |
| `opentherm-esp32c3.yaml` | ESPHome configuration (ESP32-C3) |
| `ref/` | Reference material used to verify the circuit (not needed to build) |

Board: **64 × 30 mm, 2-layer, 4× M3 mounting holes.**
DRC (KiCad 10): **0 errors, 0 unconnected items** (only cosmetic library-link
warnings on the mounting-hole footprints).

---

## Block diagram / isolation

```
        ESP32-C3 (3.3 V domain)                Boiler (isolated) domain
   ┌──────────────────────────┐          ┌──────────────────────────────┐
   │  J1.1  +3V3               │          │                              │
   │  J1.2  GND                │          │   J2.2  OT+ ──┐              │
   │  J1.3  OT_TX ─► R4 330Ω ─►│U1.LED    │               ├─ D1..D4      │
   │                          │ (PC817)   │   J2.1  OT- ──┘  bridge      │
   │  J1.4  OT_RX ◄─ R5 1.5k   │◄U2.E      │   OT_HI (bridge +)          │
   │                 (pulldown)│ (PC817)   │   OT_LO (bridge -)          │
   │  J1.5  TX_LED ─► R6 1k ─► LED1 ─┐   │   Q1 BC858A current source  │
   │  J1.6  RX_LED ─► R7 1k ─► LED2 ─┤   │   D5 4.7V  D6 15V  D7 4.3V  │
   └──────────────────────────┘        │   └─ R1 330Ω  R2 220Ω          │
                                        └──────────────────────────────┘
                       electrical barrier = U1, U2 (PC817 optocouplers)
```

- The **boiler side** (OT+/OT−, bridge, Q1, D5–D7, R1/R2, and the boiler-side
  pins of U1/U2) is galvanically isolated from the ESP32-C3 by the two PC817
  optocouplers.
- **Transmit (ESP → boiler):** `OT_TX` drives U1's LED; U1's phototransistor
  turns on the BC858A current source, which raises the bus current from the idle
  ~7 mA ("low") to the active ~17–23 mA ("high").
- **Receive (boiler → ESP):** when the boiler raises the bus voltage to ~15–18 V,
  the 4.3 V zener + R2 turn on U2's LED; U2's phototransistor pulls `OT_RX` to
  +3.3 V (R5 is the 1.5 kΩ pull-down).

### Pin / net map

| Ref | Pin | Net | Notes |
|---|---|---|---|
| J1 | 1 | +3V3 | from ESP32-C3 3V3 |
| J1 | 2 | GND | |
| J1 | 3 | OT_TX | ESP GPIO → OpenTherm `out_pin` |
| J1 | 4 | OT_RX | ESP GPIO → OpenTherm `in_pin` |
| J1 | 5 | TX_LED | optional, active-high |
| J1 | 6 | RX_LED | optional, active-high |
| J2 | 1 | OT− | to boiler OpenTherm terminal (polarity-independent) |
| J2 | 2 | OT+ | to boiler OpenTherm terminal (polarity-independent) |
| U1 | 1/2/3/4 | A/K/E/C | TX opto: A←R4(OT_TX), K=GND, C=Q1_B, E=U1_E(D7 K) |
| U2 | 1/2/3/4 | A/K/E/C | RX opto: A←R2(Q1_C), K=OT_LO, C=+3V3, E=OT_RX |
| Q1 | 1/2/3 | B/E/C | PNP: B=Q1_B, E=OT_HI, C=Q1_C |
| D1–D4 | 1/2 | K/A | 1N4148WS bridge: D1 K=OT_HI A=OT+; D2 K=OT_HI A=OT−; D3 K=OT+ A=OT_LO; D4 K=OT− A=OT_LO |
| D5 | 1/2 | K/A | 4.7 V zener: K=Q1_C, A=OT_LO |
| D6 | 1/2 | K/A | 15 V zener: K=Q1_B, A=OT_LO |
| D7 | 1/2 | K/A | 4.3 V zener: K=U1_E, A=OT_LO |
| R1 | – | 330 Ω | OT_HI → Q1_B |
| R2 | – | 220 Ω | Q1_C → U2_A |
| R4 | – | 330 Ω | OT_TX → U1_A |
| R5 | – | 1.5 kΩ | OT_RX → GND |
| R6, R7 | – | 1 kΩ | TX_LED→LED1, RX_LED→LED2 |
| LED1, LED2 | 1/2 | K/A | green 0805, cathodes to GND |

---

## Bill of materials

| Qty | Ref | Value | Footprint / package | Notes |
|---|---|---|---|---|
| 2 | U1, U2 | PC817 | DIP-4 (7.62 mm) | PC817B/C, LTV-817, TLP785 |
| 1 | Q1 | BC858A | SOT-23 | PNP, 30 V, 0.1 A |
| 4 | D1–D4 | 1N4148WS | SOD-323 | bridge rectifier |
| 1 | D5 | 4.7 V zener | SOD-123 | BZT52C4V7 |
| 1 | D6 | 15 V zener | SOD-123 | BZT52C15 |
| 1 | D7 | 4.3 V zener | SOD-123 | BZT52C4V3 |
| 1 | R1 | 330 Ω | 0603 | |
| 1 | R2 | 220 Ω | 0603 | |
| 1 | R4 | 330 Ω | 0603 | |
| 1 | R5 | 1.5 kΩ | 0603 | RX pull-down |
| 2 | R6, R7 | 1 kΩ | 0603 | status LEDs |
| 2 | LED1, LED2 | Green | 0805 | status LEDs |
| 1 | J1 | 1×6 pin header | 2.54 mm vertical | ESP32-C3 interface |
| 1 | J2 | 2-pin terminal | 5.08 mm Phoenix MKDS 1.5/2 | to boiler OT+/OT− |
| 4 | MH1–MH4 | M3 mounting hole | 3.2 mm NPTH | |

The board needs **no on-board regulator** — it is powered from the ESP32-C3's
3V3 rail via J1.

---

## Assembly and boot checklist

1. Solder the SMD parts first (D1–D7, Q1, R1–R7, LED1/2), then U1/U2, then J1/J2.
2. With only 3.3 V applied (ESP connected, **boiler not connected**):
   - Check no short between +3V3 and GND.
   - Measure ~3.3 V at J2 across OT+ / OT−? No — with no boiler the bus is
     driven by the board itself; use the multimeter checks below only after
     connecting a 5–9 mA dummy / the boiler.
3. **Before connecting the boiler**, verify the transmit path: an idle ESP has
   `OT_TX` low; U1 must be off. With the board powered, the boiler-side bridge
   should show roughly the idle bus voltage.
4. Connect J2 to the boiler's **OpenTherm** terminals (polarity-independent) and
   set the Viessmann Vitodens 050-W heating-mode parameter to **14 = OpenTherm**
   (see the boiler commissioning guide). Other boilers: enable OpenTherm control
   in the boiler's settings.

> Wiring: use twisted-pair for the two OpenTherm wires and keep the run away
> from mains cabling.

### Basic electrical checks (with boiler connected)

- Bus idle (no transmission): ~5–9 V on OT+/OT−, idle current ~7 mA.
- When the ESP toggles `OT_TX`, the bus current rises to ~17–23 mA.
- When the boiler transmits, the bus voltage rises to ~15–18 V and `OT_RX`
  toggles.

---

## ESPHome / Home Assistant

Copy `opentherm-esp32c3.yaml` into ESPHome and adjust:

- `wifi` credentials (or use `secrets.yaml`),
- the two GPIOs: connect **J1.3 (OT_TX)** to the ESPHome `out_pin` GPIO and
  **J1.4 (OT_RX)** to the ESPHome `in_pin` GPIO. The example uses GPIO4/GPIO5.
- J1.1 → ESP 3V3, J1.2 → ESP GND. J1.5/J1.6 are optional status LEDs.

The ESPHome `opentherm:` component is the OpenTherm **master**; the ESP32-C3 is
now the thermostat. It exposes sensors (flow/return/DHW/modulation/pressure…),
binary sensors (flame, CH/DHW active, fault…), switches (CH/DHW enable) and
numbers (setpoints). Add a `climate: platform: pid` block (example included in
the YAML comments) if you want a full room thermostat in Home Assistant.

The Home Assistant side needs **no custom integration**: the ESPHome native API
auto-discovers the device and its entities.

---

## Design notes / limitations

- **Master only.** Your existing OpenTherm wall thermostat cannot be used at the
  same time. (A gateway — e.g. the `wichers/esphome-opentherm` or OTGW — is a
  different design.)
- **Isolation.** Galvanic isolation is provided by the two PC817 optocouplers.
  Keep the ESP-side and boiler-side copper separate; do not bridge them.
- This is a low-voltage SELV interface (~24 V on the bus). It does not touch
  mains. Still, work on the boiler only with it powered down and follow the
  boiler manufacturer's instructions; an incorrect connection can damage the
  boiler and may void its warranty.
- The DRC-clean result leaves 4 cosmetic `lib_footprint_mismatch` warnings on
  the mounting-hole footprints (the embedded geometry is used; Gerbers are
  unaffected).

### Re-routing

The board was routed with `fastroute` (the Rust port of Freerouting):

```powershell
& "C:\Program Files\KiCad\10.0\bin\python.exe" `
  "C:\SRC\fastroute-v0.2.0\integrations\kicad\plugins\route_cli.py" `
  opentherm-master.kicad_pcb -o opentherm-master-routed.kicad_pcb --clear `
  --mode fast --fastroute "C:\SRC\fastroute-v0.2.0\target\release\fastroute.exe"
```
