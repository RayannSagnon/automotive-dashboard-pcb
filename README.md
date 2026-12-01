# Automotive Dashboard PCB

![3D view of the board in Altium](docs/images/tachometer-board-3d.jpg)

*3D view from Altium Designer. The board has not been fabricated yet.*

This is my first PCB: a simplified car dashboard with three functions, designed in Altium Designer from the first schematic to the Gerber and drill files.

It comes from the uOttawa Supermileage electrical initiation project. Every new member of the electrical team designs their own version of the same simplified dashboard. This repository holds my version.

**Status: manufacturing files ready, not fabricated or tested.** The behaviour described below is the expected behaviour from the design, not a measured result.

## What the board does

| Function | How it works |
| --- | --- |
| LED tachometer | A potentiometer simulates engine speed with a voltage between 0 and 5 V. A TLV1704 quad comparator compares it with four reference voltages and lights one more LED at each threshold. |
| Turn signals | A TLC555 in astable mode blinks the left and right LEDs at about 1.5 Hz. A two-position DIP switch picks the side. Both positions on give the hazard lights. |
| Automatic headlights | A second TLC555, wired as a Schmitt inverter, reads a divider made with a light-dependent resistor and turns two white LEDs on in the dark. |
| USB-C power | VBUS feeds the 5 V rail for the whole board. The connector is wired for power only. |

### Expected tachometer behaviour (not tested yet)

| RPM_SIGNAL | LEDs on |
| --- | --- |
| Under 1 V | None |
| 1 to 2 V | 1 (green) |
| 2 to 3 V | 2 (green, green) |
| 3 to 4 V | 3 (green, green, yellow) |
| Over 4 V | 4 (green, green, yellow, red) |

## Design choices

- **Comparator.** I used a TLV1704 quad comparator instead of the LM339 in the club's reference design. One package holds the four comparators of the tachometer.
- **Reference ladder.** Five 10 kΩ resistors in series between 5 V and GND give the four references: 1, 2, 3 and 4 V.
- **LED drive.** Each LED goes from 5 V through its resistor to a comparator output, which pulls it low when the signal passes the threshold.
- **Turn signal timing.** T = 0.693 × (R14 + 2 × R15) × C1 = 0.693 × (100 kΩ + 2 × 430 kΩ) × 1 µF ≈ 0.67 s, about 1.5 Hz.
- **Headlight thresholds.** The TLC555 switches at 1/3 and 2/3 of VDD. With R18 = 10 kΩ, the LEDs turn on when the LDR goes above about 20 kΩ (dark) and off below about 5 kΩ (bright). The gap between the two thresholds keeps the LEDs from flickering when the light sits near the limit.
- **USB-C power request.** A 5.1 kΩ resistor from CC1 and from CC2 to GND tells the source to supply 5 V. The data pins stay unconnected.
- **Schematic structure.** Four sheets (tachometer, turn signals, headlights, USB-C power). Signals are connected with net labels so each one reads by name.

## Problems I ran into

**I drew the schematic twice.** The first version was unreadable: wires crossed everywhere, and I had repeated a part. I started over and used net labels for every signal.

**A short I caught before fabrication.** The potentiometer's wiper (R7, pin 2) was tied to the +5 V net. Turning the knob to one end would have connected +5 V directly to GND through the potentiometer track. I connected the wiper only to RPM_SIGNAL, kept the two ends on +5 V and GND, and updated the PCB from the corrected schematic.

**Parts that were not available.** Two parts from the original design were discontinued or out of stock. I replaced them with equivalents listed at Digi-Key (see the BOM).

## Layout

![PCB layout on two layers](docs/images/dashboard-pcb-layout.png)

- Two-layer board, placed and routed in Altium.
- Last design rule check (9 Nov 2026): no unrouted nets, no clearance violations and no shorts. It still lists 37 violations: 28 solder mask sliver and 9 silkscreen over solder mask. They concern manufacturing, not the circuit, and I still have to clean them up before ordering. The full report is in [`docs/drc-report.html`](docs/drc-report.html).

## Schematics

| | |
| --- | --- |
| ![Tachometer](docs/images/tachometer-schematic.png) | ![USB-C power](docs/images/usb-c-schematic.png) |
| ![Turn signals](docs/images/turn-signals-schematic.png) | ![Automatic headlights](docs/images/headlights-schematic.png) |

All sheets and the layout are in one PDF, readable without Altium: [`docs/schematic-and-layout.pdf`](docs/schematic-and-layout.pdf).

## Repository contents

```
hardware/        Altium project: 4 schematic sheets, PCB, libraries, output job
docs/            Schematic and layout PDF, DRC report, images
manufacturing/   Gerber and NC drill files (zip), bill of materials (CSV)
```

To open the design, open `hardware/UOSM_Electrical_Initiation.PrjPcb` in Altium Designer. The PCB document is `UOSM_Custom_Board_.PcbDoc`.

## Key parts

| Part | Role |
| --- | --- |
| TLV1704AIPWR | Quad comparator, tachometer |
| TLC555CDR (×2) | Turn signal timer, headlight Schmitt inverter |
| RK09L1140A2U | 10 kΩ potentiometer, simulated engine speed |
| GL5528 | Light-dependent resistor |
| Molex 2137160001 | USB-C receptacle, power only |
| CTS 206-2ST | Two-position DIP switch, turn signals |

The full list with part numbers is in [`manufacturing/bom.csv`](manufacturing/bom.csv).

## What comes next

1. Clean up the 37 solder mask and silkscreen warnings.
2. Order the board and solder it.
3. Test each function on the bench and update this README with measured results.

## Tools

Altium Designer. Design rules from JLCPCB.

## Context

Designed by Rayann Sagnon, electrical team member at uOttawa Supermileage, as part of the team's electrical initiation project. The project brief and the reference design belong to the club. The schematic, layout and manufacturing files in this repository are my own version.
