# GK-3 → UMC1820 Hex Adapter Board — Spec

Dec 10, 2026

## Overview

The board powers a Roland GK-3 divided pickup from the UMC1820's own 12 V adapter and breaks its 13-pin output into seven 1/4" TRS jacks: six strings plus the normal-pickup signal (pin 7). The pickup side runs from an isolated supply, so its ground touches the system ground only where the user chooses with jumpers.

- **Input:** 12 V barrel from the Behringer adapter. A second barrel passes the 12 V through untouched to the UMC1820 over a barrel-to-barrel cable.
- **Pickup supply:** 12 V → LDO pre-regulator (10 V) → isolated DC-DC (±12 V) → LDOs (±7 V) → GK-3 pins 12/13.
- **Outputs:** strings 1–6 through 100 Ω + film DC-blocking cap; pin 7 wired straight to its jack, no buffer.
- **Grounding:** two jumper buses (A/B) let any ground net be tied to any other, lifted, or joined through a lift network; a jumper-switchable 1 MΩ ∥ 10 nF bleed links the pickup ground to system ground.
- **Breakout header:** 12 V, both grounds and GK pins 8–11.

**Build rules:** 2-layer PCB, 1 oz copper. SMD wherever a part exists in SMD; THT only for connectors, jumper headers, the isolated module and the film capacitors (no film parts of this value exist in practical SMD). Sourcing from LCSC first, TME or Mouser where LCSC is out or worse.

## Power architecture

The pickup gets ±7 V from two low-noise LDOs fed by a regulated, isolated ±12 V module, which itself runs from a 10 V LDO pre-regulator. The pre-regulator and the input filter keep the module's 320 kHz switching off the 12 V line that also feeds the UMC1820.

```mermaid
flowchart LR
    IN["12 V barrel in<br/>Behringer adapter"] --> PROT["Input filter<br/>ferrite bead + caps"]
    IN --> OUT["12 V out<br/>pass-through to UMC1820"]
    PROT --> PRE["Pre-regulator<br/>TPS7A4901, 10 V"]
    PRE --> DCDC["Isolated DC-DC<br/>WRA1212S-1WR2<br/>±12 V, 1.5 kV barrier"]
    subgraph PICKUP["Pickup side (isolated), ground = GK_GND"]
        POS["+7 V LDO<br/>47 µF + TPS7A4901"]
        NEG["−7 V LDO<br/>47 µF + TPS7A3001"]
        GK["GK-3 via DIN pins 12 and 13"]
    end
    DCDC -- "+12 V" --> POS
    DCDC -- "−12 V" --> NEG
    POS -- "+7 V" --> GK
    NEG -- "−7 V" --> GK
```

Only the isolated module crosses from system ground to pickup ground; the 12 V pass-through never touches the pickup side.

| Stage | Part | Setting / value | Notes |
| --- | --- | --- | --- |
| 12 V in / out | 2× DC barrel, 5.5/2.1 mm, 5 A | Pass-through | Copper pour or ≥ 2 mm traces between the two jacks. Board branch taps off after J_IN. |
| Input filter | 600 Ω ferrite bead (1206) + 10 µF X7R + 47 µF alu | — | Ahead of the pre-regulator. |
| Pre-regulator | TPS7A4901 | 10 V nominal: R1 = 73.2 k, R2 = 10 k → 9.93 V | ~12 V in, so ~2 V headroom. Max ~125 mA at full module load, ~0.26 W dissipation. |
| Isolated DC-DC | JETEKPS WRA1212S-1WR2 | 9–18 V in, ±12 V regulated, ±42 mA, 1 W, 1.5 kV | Wide input means 9.93 V sits comfortably in range. 10 µF X7R at its input. |
| Preload | 3.0 kΩ **2512** per rail, COM to each output | 4 mA per rail (≈10 % of rated), 48 mW | Keeps the module in regulation at light load. Use the full 2512 footprint, no thermal relief. |
| LDO input caps | 47 µF alu + 1 µF X7R per rail | No series resistor | Bulk and HF decoupling between the module and the LDOs; the LDOs' PSRR rejects the switching ripple. |
| +7 V LDO | TPS7A4901 | R1 = 48.7 k, R2 = 10 k → +7.01 V | 10 nF on NR/SS, 10 nF feed-forward across R1, 10 µF X7R in and out. |
| −7 V LDO | TPS7A3001 | R1 = 48.7 k, R2 = 10 k → −6.95 V | Same cap scheme. Its thermal pad goes to GND, like the TPS7A4901 (datasheet SBVS125D: "The GND pin must be tied directly to the PowerPAD"), not to the negative input. |
| Current-measure jumpers | 1×2 header in series with each ±7 V rail before DIN pins 12/13 | Shunt fitted for normal use | Pull the shunt and insert an ammeter to read the GK-3's draw. |
| Power LED | Green 0805 + 4.7 kΩ on the board branch | ~1.8 mA | SYS side only. |

**Current budget.** Each rail has ~38 mA left for the GK-3 after the preload. The GK-3's draw is not published: measure it at bring-up. If it exceeds ~35 mA on either rail, move to a 2 W ±12 V module (for example A1212S-2WR3, then run the pre-regulator at 11.0 V, which leaves less than 0.3 V margin to its 10.8 V minimum input).

**Divider formulas.** TPS7A4901: Vout = 1.194 V × (1 + R1/R2). TPS7A3001: Vout = −1.184 V × (1 + R1/R2). Confirm both reference voltages against the current datasheets before ordering resistors.

## Signal path

Each string reaches its jack through 100 Ω and a 4.7 µF film capacitor; pin 7 goes straight to its jack. All seven jacks are identical stereo TRS parts, so each can be wired TS-style or pseudo-balanced with a jumper.

**13-pin DIN (GK side)**

| DIN pin | Signal | Goes to |
| --- | --- | --- |
| 1–6 | Strings 1–6 (expected high E → low E; confirm at bring-up) | String channels J1–J6 |
| 7 | Normal guitar pickups (passive, high impedance) | J7 tip, direct |
| 8 | GK volume (DC control) | Breakout header |
| 9 | Not used | Breakout header |
| 10 | S1 switch | Breakout header |
| 11 | S2 switch | Breakout header |
| 12 | +7 V | +7 V LDO via current-measure jumper |
| 13 | −7 V | −7 V LDO via current-measure jumper |
| Shell | Pickup ground | GK_GND |

**String channel (×6)**

1. DIN pin n → 100 Ω 0805 thin-film resistor.
2. → 4.7 µF film capacitor (DC block) → Jn tip.
3. 100 kΩ 0805 from Jn tip to GK_GND, so the capacitor's jack side never floats.

The high-pass corner is about 3.4 Hz into a 10 kΩ input and lower into Hi-Z, far below the 82 Hz low E. Give the film cap a dual footprint (10 mm and 15 mm lead pitch) so the LCSC and Mouser options both fit.

**Pin 7 channel.** DIN pin 7 → J7 tip, no resistor, no capacitor, no buffer. Keep the trace short and away from the DC-DC module: it carries a passive, high-impedance pickup.

**Jacks J1–J7.** Neutrik NMJ6HCD2, 1/4" stereo, horizontal PCB mount. Leave the switching contacts unconnected.

**Ring-mode header per jack (H_RINGn, 1×3):** pin 1 = GK_GND, pin 2 = Jn_RING, pin 3 = Jn_SLV.

| Shunt position | Ring connects to | Use |
| --- | --- | --- |
| 1–2 | GK_GND | Pseudo-balanced: hot = signal, cold = source ground (default) |
| 2–3 | Sleeve | Behaves like a TS cable |
| Open | Nothing | Ring floats (test only) |

## Ground system

Every ground net gets a 3-pin header that puts it on bus A, bus B, or nowhere; two 2-pin headers join the buses directly or through a lift network. This reaches any split of the nets into two groups, plus any net left isolated, with 18 shunts instead of a full point-to-point matrix.

**Nets**

- **GK_GND:** isolated side. DIN shell, DC-DC COM, ±7 V LDO grounds, 100 k bleed resistors, ring-mode header pin 1.
- **SYS_GND:** 12 V return, which is the UMC1820's ground through the adapter.
- **J1_SLV … J7_SLV:** each jack's sleeve on its own net (cable shield, and the interface's ground at the far end).
- **CHASSIS:** mounting holes and the enclosure lug.

**Headers**

| Ref | Pins | Function |
| --- | --- | --- |
| H_BUS_GK, H_BUS_SYS, H_BUS_CH, H_BUS_J1 … H_BUS_J7 (10×) | 1×3: BUS_A – net – BUS_B | Shunt 1–2 puts the net on bus A, 2–3 on bus B, open isolates it |
| H_LINK | 1×2: BUS_A – BUS_B | Joins the buses directly |
| H_LIFT | 1×2: BUS_A – (100 Ω ∥ 100 nF) – BUS_B | Joins the buses through a ground-lift network |
| H_BLEED | 1×2: GK_GND – (1 MΩ ∥ 10 nF C0G) – SYS_GND | Switchable bleed so the pickup side never floats completely |

**Starting configurations**

| Config | Ring-mode headers | Bus A | Bus B | Links | Bleed | Ground path for the pickup |
| --- | --- | --- | --- | --- | --- | --- |
| 1 (default) | All 1–2 | GK_GND, J1–J7_SLV | — | Open | Off | Cable shields to the interface |
| 2: shield lifted at source | All 1–2 | GK_GND, SYS_GND | J1–J7_SLV | Open | Off | 12 V return; shields grounded only at the interface |
| 3: RF tie | All 1–2 | GK_GND, J1–J7_SLV | SYS_GND | H_LIFT | Off | Shields, plus 100 Ω ∥ 100 nF to system ground |
| 4: floating + bleed | All 1–2 | GK_GND, J1–J7_SLV | — | Open | On | Shields, plus 1 MΩ to system ground |

**Rules**

- GK_GND must always have at least one path: a sleeve, SYS_GND or the bleed. With none, the strings and the player's hands float.
- Ring-mode 2–3 (ring to sleeve) only makes sense when that sleeve's bus also carries GK_GND.
- In a metal enclosure, check whether the jacks' threaded noses touch the sleeve contact. If they do, the panel shorts all sleeves to CHASSIS: use insulating washers or a non-conductive panel.

## Breakout header

One 1×8 2.54 mm header (H_EXT) carries 12 V and the GK control pins for future add-ons, such as a microcontroller reading the GK switches.

| Pin | Net | Side |
| --- | --- | --- |
| 1 | +12V_SYS | System |
| 2 | SYS_GND | System |
| 3 | GK_GND | Pickup |
| 4 | GK pin 8 (volume) | Pickup |
| 5 | GK pin 9 (not used) | Pickup |
| 6 | GK pin 10 (S1) | Pickup |
| 7 | GK pin 11 (S2) | Pickup |
| 8 | No connect (key) | — |

The header spans both sides of the isolation gap. Anything plugged in that uses 12 V and also reads pins 8–11 will tie GK_GND to SYS_GND, so label the silkscreen "SYS" and "GK" over the two groups.

## PCB layout (2 layers)

The board splits into a system zone (12 V, pre-regulator) and a pickup zone (±12 V, LDOs, DIN, jacks), with the isolated module bridging them. The isolation is for ground-loop control, not safety, but keep it clean so the jumpers decide every ground connection.

- **Isolation gap:** ≥ 3 mm of bare board between system and pickup copper on both layers. Only the DC-DC module, the H_BLEED network, the bus headers that carry SYS_GND and H_EXT pins 1–2 may cross it. No pour crosses it.
- **Ground pours:** bottom layer = SYS_GND pour under the system zone, GK_GND pour under the pickup zone. Top layer = signals plus local pours, stitched to the bottom every ~10 mm.
- **Placement, left to right:** barrel jacks and input protection → pre-regulator → DC-DC module → ±7 V LDOs → DIN socket. Jacks J1–J7 in a row along the opposite edge, each with its H_RINGn and H_BUS_Jn headers directly behind it.
- **Noise distance:** keep the DC-DC module ≥ 25 mm from the DIN socket, the pin 7 trace and all string traces. Route string traces over unbroken GK_GND pour and never under the module.
- **12 V pass-through:** ≥ 2 mm traces or a pour between the two barrels, kept inside the system zone.
- **Thermal:** TPS7A4901 pads to their ground pour with ≥ 4 vias. TPS7A3001 pad to its GND pour the same way (≥ 4 vias), not to the negative input. 2512 preloads on generous pads, no thermal relief needed at 48 mW.
- **Test points:** +12V_SYS, +10V_PRE, +12V_ISO, −12V_ISO, +7V, −7V, GK_GND, SYS_GND. Use pads or 1×1 header pins.
- **Silkscreen:** label every jumper position (A / B, PB / TS), the configuration table from the ground section, and string numbers on J1–J7.
- **Mounting holes:** 4× M3, plated, on CHASSIS net only.

## Bill of materials

Everything is in stock at LCSC except the jacks, which are cheaper and deeper-stocked at TME. Prices and stock were checked via KINA on 10 Dec 2026, for one board. The isolated module has only 11 in stock: order spares now.

| Ref | Qty | Part | Package | Source · number | Unit price | Stock |
| --- | --- | --- | --- | --- | --- | --- |
| PS1 | 1 | JETEKPS WRA1212S-1WR2, 9–18 V in, ±12 V, 1 W | SIP, THT | LCSC C5379639 | $5.20 | 11 |
| U1, U2 | 2 | TI TPS7A4901DGNR (pre-reg 10 V, +7 V) | HVSSOP-8 | LCSC C16430 | $1.63 | 6,734 |
| U3 | 1 | TI TPS7A3001DGNR (−7 V) | HVSSOP-8 | LCSC C33835 | $2.02 | 2,029 |
| J_IN, J_OUT | 2 | XKB DC-012-5A-2.0 barrel, 5 A | THT | LCSC C381117 | $0.23 | 4,991 |
| FB1 | 1 | APBE3216-601 ferrite, 600 Ω, 2.1 A | 1206 | LCSC C50326104 | $0.04 | 83,136 |
| R_PL1, R_PL2 | 2 | 3.0 kΩ 1 W 1 % preload | **2512** | LCSC C728188 | $0.10 | 11,432 |
| R_FB | 1 | 73.2 kΩ 1 % | 0805 | LCSC C273873 | $0.005 | 4,799 |
| R_FB | 2 | 48.7 kΩ 1 % | 0805 | LCSC C416854 | $0.014 | 2,912 |
| R_FB | 3 | 10 kΩ 0.1 % thin film | 0805 | LCSC C110775 | $0.036 | 431,945 |
| C (bulk ceramic) | 8 | 10 µF 50 V X7R | 1206 | LCSC C5449000 | $0.10 | 128,612 |
| C (bulk alu) | 4 | 47 µF 35 V aluminium | D6.3×5.4 SMD | LCSC C2836440 | $0.03 | 297,951 |
| C | 4 | 1 µF 50 V X7R | 0805 | LCSC C726584 | $0.04 | 353,747 |
| C (NR, FF, bleed) | 7 | 10 nF 50 V C0G | 0805 | LCSC C2971995 | $0.04 | 102,691 |
| C (decoupling, lift) | 10 | 100 nF 50 V X7R | 0805 | LCSC C282732 | $0.01 | 829,815 |
| LED1 + R | 1 + 1 | Green LED + 4.7 kΩ | 0805 | LCSC C965815 + C140869 | $0.01 | 1.5 M |
| J_DIN | 1 | Minlenda MLD-DS-13-04, 13-pin DIN female, right angle | THT | LCSC C54622633 | $0.73 | 103 |
| J1–J7 | 7 | Neutrik NMJ6HCD2, 1/4" stereo, horizontal | THT | TME NTR-NMJ6HCD2 (Mouser 550-22302) | €1.57 | 2,653 |
| R_S1–R_S6 | 6 | 100 Ω 0.1 % thin film | 0805 | LCSC C478885 | $0.07 | 288,273 |
| C_B1–C_B6 | 6 | 4.7 µF 100 V polyester film, 10 mm pitch | THT | LCSC C2840821 | $0.57 | 1,809 |
| (alt) C_B1–C_B6 | 6 | TDK B32522C0475J189, 4.7 µF 63 V, 15 mm pitch | THT | Mouser 871-B32522C0475J189 | €2.39 | 1,501 |
| R_D1–R_D6 | 6 | 100 kΩ 0.1 % thin film | 0805 | LCSC C122537 | $0.04 | 238,137 |
| R_LIFT | 1 | 100 Ω (with one 100 nF above) | 0805 | LCSC C478885 | $0.07 | — |
| R_BLEED | 1 | 1 MΩ 0.1 % thin film | 0805 | LCSC C706228 | $0.07 | 79,949 |
| H_BUS, H_RING | 17 | 1×3 pin header 2.54 mm | THT | LCSC C2937625 | $0.02 | 858,671 |
| H_LINK, H_LIFT, H_BLEED, H_I+, H_I− | 5 | 1×2 pin header 2.54 mm | THT | LCSC C32713268 | $0.02 | 140,499 |
| H_EXT | 1 | 1×8 pin header 2.54 mm | THT | LCSC C54876673 | $0.06 | 10,764 |
| — | 25 | Jumper shunt 2.54 mm, closed top | — | LCSC C100114 | $0.01 | 327,365 |

**Not on the board:** a 5.5/2.1 mm barrel-to-barrel cable to the UMC1820, seven TRS cables, and a Roland GKC-5 cable to the guitar. Check the UMC1820's DC socket size before ordering the barrel jacks and cable.

## Bring-up and open checks

Power the board without the guitar first, then measure the GK-3's current before trusting the 1 W module.

1. **Bare board, no guitar:** confirm 12 V pass-through polarity at J_OUT, then +10V_PRE, ±12 V and ±7 V at the test points. Check continuity between GK_GND and SYS_GND with every jumper open: it should read open.
2. **Ripple:** scope ±7 V with a short ground spring. Expect no visible 320 kHz component.
3. **GK-3 current:** pull H_I+ and H_I−, insert an ammeter on each, plug in the guitar. Above ~35 mA on either rail, switch to a 2 W module.
4. **String order:** pluck each string and note which jack it lands on; update the silkscreen if pin 1 is not high E.
5. **Ground configurations:** record the noise floor at the UMC1820 (strings muted, fixed gain) for configs 1–4 and keep the quietest.

**Open checks before ordering**

- [ ] DIN footprint: print Minlenda MLD-DS-13-04 at 1:1 and test it against a GK cable plug.
- [ ] WRA1212S-1WR2 datasheet: minimum load, maximum capacitive load, pinout.
- [ ] TPS7A4901 / TPS7A3001 datasheets: reference voltages, NR/SS and feed-forward values.
- [ ] UMC1820 DC socket size and polarity.
- [ ] NMJ6HCD2: whether the threaded nose connects to the sleeve.
