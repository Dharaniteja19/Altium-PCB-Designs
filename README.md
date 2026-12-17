# Altium PCB projects

**M. Dharani Teja** · Electronics and Communication Engineering · IIITDM Kurnool

Three two-layer analog boards designed in Altium Designer. Select a preview to open the project folder, or [explore all nine 3D views in the portfolio](https://dharaniteja19.github.io/#boards).

| Battery monitor | Adjustable DC supply | Triangle-wave generator |
| :---: | :---: | :---: |
| [![Battery monitor](Battery_Monitor/battery-angled.webp)](Battery_Monitor/) | [![Adjustable DC supply](LM317_Adjustable_Supply/supply-angled.webp)](LM317_Adjustable_Supply/) | [![Triangle-wave generator](Triangle_Wave_Generator/triangle-angled.webp)](Triangle_Wave_Generator/) |
| LM339N | LM317KCS | LM741 |

## Battery monitor

Four comparator channels drive four LEDs. Trimmers set the individual switching thresholds.

[Project](Battery_Monitor/Battery_Monitor.PrjPcb) · [Schematic](Battery_Monitor/Battery_Monitor_schematic.SchDoc) · [PCB layout](Battery_Monitor/Battery_Monitor_pcb.PcbDoc) · [Download ZIP](Battery_Monitor/battery-altium.zip)

## Adjustable DC supply

A single LM317 regulator uses a feedback network, protection diode and terminal blocks. The original project filename retains the dual-channel assignment name.

[Project](LM317_Adjustable_Supply/Dual_adjustable_LM317_supply_A.PrjPcb) · [Schematic](LM317_Adjustable_Supply/Sheet1.SchDoc) · [PCB layout](LM317_Adjustable_Supply/PCB1.PcbDoc) · [Download ZIP](LM317_Adjustable_Supply/supply-altium.zip)

## Triangle-wave generator

A switching stage reverses the slope of an integrator to generate a triangular waveform.

[Project](Triangle_Wave_Generator/triangular_wave_generator.PrjPcb) · [Schematic](Triangle_Wave_Generator/triangular_wave_gen.SchDoc) · [PCB layout](Triangle_Wave_Generator/triangular_wave_gen.PcbDoc) · [Download ZIP](Triangle_Wave_Generator/triangle-altium.zip)

## Opening the designs

1. Download and extract the ZIP for one board. Keep the schematic and layout beside the project file.
2. Open the .PrjPcb file in Altium Designer.
3. Check the schematic and layout together. Run design-rule checks and regenerate manufacturing outputs before fabrication.

## Verification and preview notes

All three saved Altium design-rule reports recorded zero violations. These checks cover PCB design rules. They do not establish electrical performance or fabrication readiness.

The images were rendered in KiCad from the original Altium layouts and embedded STEP models. The LM317 protection diode and both LM741 packages appear as footprints only in the previews.
