# relay-R4-HA — ESP32-C3 dry-contact relay (ESPHome basic-R4 pin-compatible)

A small relay board for the **ESP32-C3 SuperMini** (the Taobao board), made by
replacing the OpenTherm circuit of the *opentherm-master* shield with one
**SPDT dry-contact relay**.

The **mechanical outline, mounting holes, SuperMini sockets and screw-terminal
positions are identical to the OpenTherm shield** — same 80.5 × 31 mm board,
same enclosure.

The GPIO assignment deliberately matches the **ESPHome basic-R4 relay configuration**:
**relay on GPIO4**, **button on GPIO9** (input, pull-up, active-low).
GPIO9 is the **SuperMini's own onboard BOOT button** — no extra switch is
fitted on this board.  The entity names stay the same (`switch` Tomada /
`binary_sensor` button_1).  The button only reports its state until an
`on_press` action is added (see the ESPHome section); with that action it
toggles the relay.

---

## Status

- Schematic: complete, **ERC clean** (0 violations).
- PCB: **routed** — 2 layers; KiCad DRC: **0 errors, 0 unconnected**.
  (4 harmless library warnings for the M3 mounting holes.)
- **GND copper pour on B.Cu**, refilled and saved.
- 1.0 mm wide tracks on the three relay-contact nets (`RELAY_COM`, `RELAY_NO`,
  `RELAY_NC`); all other tracks 0.25 mm (0.20 mm only at pad necks on `+5V`,
  `PANEL_LED_A`, `RELAY`).
- This is a **dry contact** relay: the contact is isolated from the 5 V / 3V3
  logic and from the board GND.

---

## Mechanical (unchanged from the OpenTherm shield)

- Board: **80.5 × 31 mm**, 1.6 mm FR4, 2-layer.
- Mounting: 4× **M3 (3.2 mm NPTH)** at (1.75, 3.0), (49.75, 3.0),
  (1.75, 27.0), (49.75, 27.0) — a symmetric **48 × 24 mm** rectangle.
- **J1 / J2** — SuperMini sockets, 1×8, 2.54 mm pitch, 15.24 mm row spacing;
  USB-C end faces left (x ≈ 0); C3 body over x 0..22.5, y 6..24 mm.
- **J3** — **3-pin** 5.08 mm screw terminal, right edge (x ≈ 60.5; pins at y 20.00 / 14.92 / 9.84).
- **J4** — 3-pin 5.08 mm screw terminal, left edge (x ≈ −8; pins at y 27.16 / 22.08 / 17.00).
- **J5** — 2-pin 5.08 mm screw terminal, left edge (x ≈ −8.33; pins at y 8.04 / 2.96).

---

## Layout (K1 rotated, contacts toward J3)

**K1 is at rotation 0°** — the contact side faces right toward J3, the coil
pins are at the left/top, next to the driver.  (The earlier pass had K1 at
180°, which put the contacts on the wrong side.)

| part | position (mm) | rot |
|---|---|---|
| K1 | 35.5, 15.0 | 0° |
| Q1 | 33.5, 3.3 | 0° |
| D1 | **40.5, 3.0** (top band, open space) | 0° |
| R1 | 27.5, 6.0 | 0° |
| R2 | 28.5, 11.5 | 0° |
| R3 / LED1 | 27.0, 23.5 / 32.0, 24.0 | 0° |
| R4 / LED2 | 27.0, 27.5 / 32.5, 27.5 | 0° |
| R5 | 8.0, 27.0 | 0° |
| J3 | 60.5, 20.0 | 90° |

D1 sits in the open top area beside Q1 — clear of the relay body and of J3,
so it can be reached and replaced with a soldering iron without touching the
relay or the screw terminal.

---

## Connectors

### J5 — 5 V input (2-pin, left edge)

| pin | net | |
|---|---|---|
| 1 | +5V | 5 V supply in (feeds J2.1 = SuperMini 5V, and the relay coil) |
| 2 | GND | 0 V |

The SuperMini's onboard regulator makes 3V3 from this 5 V.

### J3 — RELAY OUT, potential-free changeover contact (3-pin, right edge)

| pin | net | relay pin | |
|---|---|---|---|
| 1 | RELAY_COM | K1.1 (COM) | common contact |
| 2 | RELAY_NO | K1.3 (NO) | normally open — **closed when the relay is energised** |
| 3 | RELAY_NC | K1.4 (NC) | normally closed — **closed when the relay is released** |

All three contacts are now brought out (COM / NO / NC).  Wiring example (boiler
thermostat input): boiler contact across J3.1 and J3.2 (uses NO).

Silkscreen labels: **NC** above the connector (pin 3 / top end) and **COM** below
it (pin 1 / bottom end).  The long footprint Value text `RELAY OUT COM/NO/NC`
is hidden (it was sticking out past the right board edge).

### J4 — PANEL LED, relay-state indicator (3-pin, left edge)

| pin | net | |
|---|---|---|
| 1 | PANEL_LED_A | LED **anode** — supplied from +5V through **R5 330 Ω** |
| 2 | COIL_L | LED **cathode** return — pulled low by Q1 when the relay is ON |
| 3 | GND | 0 V (spare) |

Connect an external panel LED **anode → J4.1, cathode → J4.2**. It is wired
directly across the relay-coil drive, so it shows the actual relay state with
no GPIO or firmware needed:

- relay open (`GPIO4` low, coil off) → COIL_L ≈ +5 V → both ends of the LED at
  +5 V → **LED off**;
- relay closed (`GPIO4` high, coil on) → COIL_L ≈ 0.2 V → current flows
  +5 V → R5 → LED → Q1 → GND → **LED on** (~8 mA for a 2 V green/red LED).

The current is limited by R5 (330 Ω) — shorting the J4.1/J4.2 wires is
harmless (≤15 mA from +5 V). No 3.3 V is brought to any external connector
any more; the `+3V3` pin of the SuperMini (J2.3) is left unconnected/spare.
If a longer or brighter LED is wanted, change R5 (e.g. 220 Ω; stays ≤ 23 mA).

### J1 — SuperMini left row (socket)

| J1 pin | SuperMini pin | Net | |
|---|---|---|---|
| 1 | GPIO5 | — | nc |
| 2 | GPIO6 | — | nc |
| 3 | GPIO7 | — | nc |
| 4 | GPIO8 | — | nc |
| 5 | **GPIO9** | — (nc on carrier) | SuperMini's onboard BOOT button (inside the module; pull-up in ESPHome) |
| 6 | GPIO10 | — | nc |
| 7 | GPIO20 | — | nc |
| 8 | GPIO21 | — | nc |

### J2 — SuperMini right row (socket)

| J2 pin | SuperMini pin | Net | |
|---|---|---|---|
| 1 | 5V | +5V | from J5.1 |
| 2 | GND | GND | |
| 3 | 3V3 | +3V3 | spare (no longer routed to a connector) |
| 4 | **GPIO4** | `RELAY` | → R1 1k → Q1 base (relay driver) |
| 5 | GPIO3 | — | nc |
| 6 | GPIO2 | — | nc |
| 7 | GPIO1 | `LED1_DRV` | → R3 1k → LED1 → GND |
| 8 | GPIO0 | `LED2_DRV` | → R4 1k → LED2 → GND |

---

## Circuit

```
GPIO4 (J2.4) ── R1 1k ──┬── Q1 BC817 base (pin 1)
                         │
                       R2 10k
                         │
                        GND

Q1 BC817 (SOT-23):  1 = B, 2 = E (GND), 3 = C (COIL_L)

+5V ──┬────────────── K1 coil pin 2
      │               
      D1 1N4148WS      K1 coil pin 5 ── COIL_L ── Q1 collector (pin 3)
      (cathode / pin1 = +5V, anode / pin2 = COIL_L — flyback)
      │
     +5V

K1 contact (SANYOU SRD Form C):
  pin 1 = COM → J3.1
  pin 3 = NO  → J3.2
  pin 4 = NC  → J3.3

LED1:  GPIO1 (J2.7) ── R3 1k ── LED1 anode, LED1 cathode ── GND   (GREEN = relay ON)
LED2:  GPIO0 (J2.8) ── R4 1k ── LED2 anode, LED2 cathode ── GND   (RED/AMBER = status)

SW1:   none on the carrier — GPIO9 (J1.5) is the SuperMini's own BOOT button

PANEL LED:  +5V ── R5 330R ── J4.1 ── |>| ── J4.2 ── COIL_L (Q1 collector)
            (external LED: anode to J4.1, cathode to J4.2; lights when relay ON)
```

Operation: **GPIO4 high → Q1 conducts → coil energised → COM–NO closed**.
GPIO4 low / high-Z (reset: R2 10 kΩ pulls the base to GND) → relay released →
COM–NO open.  Active-high, the same polarity as the basic-R4 relay output.

### Relay

**SANYOU SRD-05VDC-SL-C** — SPDT Form C, 5 V DC coil (~70 mA), contact rating
10 A 250 VAC / 10 A 30 VDC.  Footprint `Relay_THT:Relay_SPDT_SANYOU_SRD_Series_Form_C`
(also fits the common Songle SRD-05VDC-SL-C).

Pin mapping used (per the KiCad symbol): 1=COM, 2=coil, 3=NO, 4=NC, 5=coil.

### Why the flyback diode and the base pulldown

- **D1** (1N4148WS across the coil, cathode to +5V) clamps the inductive kick
  when Q1 switches off.
- **R2** (10 kΩ base→GND) keeps Q1 off while the C3's GPIO4 is still high-Z
  during reset / boot, so the relay cannot chatter at power-up.
- Coil draw ≈ 70 mA at 5 V, supplied from J5 (+5V also feeds the SuperMini).

---

## Home Assistant / ESPHome

The GPIO4 (relay) and GPIO9 (button) assignment is the same as in ESPHome's
basic-R4 relay configuration. Your existing ESPHome configuration works unchanged — it only
**reports** `button_1`; to make the SuperMini's BOOT button switch the relay
add the `on_press: switch.toggle` action shown here:

```yaml
esphome:
  name: releu-centrala-r4
  friendly_name: releu centrala r4

esp32:
  board: esp32-c3-devkitm-1
  variant: esp32c3
  framework:
    type: esp-idf

logger:
api:
ota:
  - platform: esphome

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: "releu-centrala-r4 Fallback"
    password: "ChangeMe123"

captive_portal:

binary_sensor:
  - platform: gpio
    name: button_1
    id: button_1
    pin:
      number: GPIO9
      inverted: true
      mode:
        input: true
        pullup: true
    on_press:
      then:
        - switch.toggle: switch_1

switch:
  - platform: gpio
    name: Tomada
    id: switch_1
    pin:
      number: GPIO4
    restore_mode: ALWAYS_OFF
```

`switch_1` ON = GPIO4 high = relay pulled in = COM–NO closed.
`button_1` is true when GPIO9 is pulled low (SuperMini BOOT button pressed). With the `on_press`
action above a short press toggles `switch_1` (ON ↔ OFF), so the button can
switch the relay on and off locally as well as from Home Assistant.

Note: GPIO9 is the ESP32-C3 boot-strap pin — holding the SuperMini's BOOT
button while powering up forces ROM download mode.  Pressing it at runtime is
read by `button_1`, and the `on_press` action toggles the relay.

### On-board LEDs

- **LED1 — green — relay ON indicator (GPIO1)**. It mirrors `switch_1`:

  ```yaml
  switch:
    - platform: gpio
      name: Tomada
      id: switch_1
      pin:
        number: GPIO4
      restore_mode: ALWAYS_OFF
      on_turn_on:
        then:
          - output.turn_on: led1
      on_turn_off:
        then:
          - output.turn_off: led1
  ```

  An `on_boot` block (priority -100) also sets LED1 from the restored switch
  state, so the LED is correct after a reboot.

- **LED2 — red/amber — status / pairing (GPIO0)**: solid ON when WiFi is
  connected, blinks at ~1 Hz while it is not (fallback AP / pairing):

  ```yaml
  # internal light object, only used so the interval can light.toggle LED2
  light:
    - platform: binary
      id: led2_light
      internal: true
      output: led2
      restore_mode: ALWAYS_OFF

  interval:
    - interval: 500ms
      then:
        - if:
            condition:
              wifi.connected:
            then:
              - output.turn_on: led2
            else:
              - light.toggle: led2_light
  ```

Both are active-high: GPIO → 1 kΩ → LED anode, cathode → GND. The complete
implementation is in **[relay-r4-ha.yaml](relay-r4-ha.yaml)**.


---

## BOM

| Ref | Value | Footprint |
|---|---|---|
| K1 | SRD-05VDC-SL-C (SANYOU/Songle SRD Form C, 5 V coil) | Relay_THT:Relay_SPDT_SANYOU_SRD_Series_Form_C |
| Q1 | BC817 (NPN, SOT-23) | Package_TO_SOT_SMD:SOT-23 |
| D1 | 1N4148WS | Diode_SMD:D_SOD-123 |
| R1 | 1 kΩ | 1206 hand-solder pads |
| R2 | 10 kΩ | 1206 hand-solder pads |
| R3, R4 | 1 kΩ | 1206 hand-solder pads |
| R5 | 330 Ω | 1206 hand-solder pads (panel LED series resistor) |
| LED1 | **Green**, 0805 — relay ON (GPIO1) | LED_SMD:LED_0805_2012Metric |
| LED2 | **Red or amber**, 0805 — status/pairing (GPIO0) | LED_SMD:LED_0805_2012Metric |
| J1, J2 | 1×8, 2.54 mm **female socket** | PinSocket_1x08_P2.54mm_Vertical |
| J5 | 5.08 mm 2-pin screw terminal (Phoenix MKDS 1.5-2) | TerminalBlock_Phoenix_MKDS-1,5-2-5.08 |
| J3, J4 | 5.08 mm 3-pin screw terminal (Phoenix MKDS 1.5-3) | TerminalBlock_Phoenix_MKDS-1,5-3-5.08 |
| MH1–MH4 | M3 mounting hole, 3.2 mm NPTH | MountingHole_3.2mm |

Notes: R1–R5 are 1206 (hand-solder pads) like the rest of this family.
Q1 needs an **NPN** (BC817) — the OpenTherm board's BC858A is PNP and will
not work here.  D1 is a **SOD-123** part (usually sold as 1N4148W; the schematic Value
string still reads 1N4148WS, which is normally the smaller SOD-323 - buy by package).
The relay is the only new
"big" part: ~19.5 × 15 mm body, through-hole, 5 pins.
The external panel LED is not on the board — it is wired to J4
(anode → pin 1, cathode → pin 2).

---

## Manufacturing notes

- 2-layer, 1.6 mm, F.Cu + B.Cu; solder mask both sides.
- Minimum track width 0.2 mm (pad necks on `+5V`, `PANEL_LED_A`, `RELAY`),
  everything else 0.25 mm; relay contact nets 1.0 mm.
- Clearance 0.25 mm.
- B.Cu GND pour exists and is refilled; do not remove.
- The relay contacts switch the boiler thermostat (extra-low-voltage dry
  contact). For 230 V mains use proper creepage distances / enclosure — this
  is a logic-level design with a 5 V coil and is not a certified mains product.

## Files

| file | |
|---|---|
| `relay-r4-ha.kicad_sch` | schematic (ERC clean) |
| `relay-r4-ha.kicad_pcb` | routed PCB |
| `relay-r4-ha.kicad_pro` | project |
| `relay-r4-ha.yaml` | ESPHome configuration |
| `relay-r4-ha-schematic.pdf` | schematic PDF |
| `relay-r4-ha-board.pdf` | PCB PDF |
| `relay-r4-ha-gerber.zip` | Gerbers + drill (JLCPCB-ready) |
| `relay-r4-ha-order-package.zip` | everything to order: Gerbers, BOM, schematic/board PDFs, README, ESPHome YAML |
| `gerber/` | unpacked Gerber/drill files |
| `fabrication/relay-r4-ha-bom.csv` | grouped BOM with quantity |
| `fabrication/` | DRC report, autoroute DSN/SES, preview |
| `taobao/relay-r4-ha-taobao-shopping-list.md` | Taobao shopping list for the Y3 board (quantities, search links, package notes) |
| `taobao/relay-r4-ha-taobao-bom.csv` | same Taobao list as CSV |
| `taobao/relay-r4-ha-taobao-keywords.txt` | copy/paste Taobao search keywords |
| `legacy-opentherm/` | the original OpenTherm design (superseded) |

---

## License

MIT License — see [LICENSE](LICENSE). Copyright (c) 2026 fovezea.
