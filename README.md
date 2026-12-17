# Altium PCB projects

**M. Dharani Teja** · Electronics and Communication Engineering · IIITDM Kurnool

Three two-layer analog boards designed in Altium Designer. Each project includes its schematic, PCB layout and project file.

[Explore all nine 3D views in the portfolio](https://dharaniteja19.github.io/#boards)

| Battery monitor | Adjustable DC supply | Triangle-wave generator |
| :---: | :---: | :---: |
| [![Battery monitor](battery-angled.webp)](#battery-monitor) | [![Adjustable DC supply](supply-angled.webp)](#adjustable-dc-supply) | [![Triangle-wave generator](triangle-angled.webp)](#triangle-wave-generator) |
| LM339N | LM317KCS | LM741 |

## Battery monitor

Four comparator channels drive four LEDs. Trimmers set the individual switching thresholds.

[Project](Battery_Monitor.PrjPcb) · [Schematic](Battery_Monitor_schematic.SchDoc) · [PCB layout](Battery_Monitor_pcb.PcbDoc) · [Download ZIP](battery-altium.zip)

## Adjustable DC supply

A single LM317 regulator uses a feedback network, protection diode and terminal blocks. The original project filename retains the dual-channel assignment name.

[Project](Dual_adjustable_LM317_supply_A.PrjPcb) · [Schematic](Sheet1.SchDoc) · [PCB layout](PCB1.PcbDoc) · [Download ZIP](supply-altium.zip)

## Triangle-wave generator

A switching stage reverses the slope of an integrator to generate a triangular waveform.

[Project](triangular_wave_generator.PrjPcb) · [Schematic](triangular_wave_gen.SchDoc) · [PCB layout](triangular_wave_gen.PcbDoc) · [Download ZIP](triangle-altium.zip)

## Opening the designs

1. Download a project ZIP and extract it with the folder structure intact.
2. Open the corresponding .PrjPcb file in Altium Designer.
3. Check the schematic and layout together. Regenerate design-rule checks and fabrication outputs for your intended board revision.

Each ZIP contains the project, schematic and board layout. Generate new manufacturing files in Altium Designer before fabrication.

## Verification and preview notes

All three saved Altium design-rule reports recorded zero violations. These checks cover PCB design rules. They do not establish electrical performance or fabrication readiness.

The images were rendered in KiCad from the original Altium layouts and embedded STEP models. The LM317 protection diode and both LM741 packages appear as footprints only in the previews.
