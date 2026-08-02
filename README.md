# RTL to GDSII — Complete Workflow (Verilator → Yosys → OpenLane → OpenROAD)
## Pipeline Overview

```
Verilog RTL
    ↓
Verilator (Lint + Simulation + Waveform)
    ↓
Yosys (Standalone Synthesis + Netlist View)
    ↓
OpenLane (Full RTL-to-GDSII Automated Flow)
    ↓
OpenROAD GUI (View Routed Layout)
    ↓
Magic / KLayout (GDS View, DRC)
    ↓
Netgen (LVS)
    ↓
Final GDSII (Tapeout Ready)
```

---

## Stage 1 — RTL (Verilog Source)

Example (`or_gate.v`):
```verilog
module or_gate(
    input a,
    input b,
    output y
);

assign y = a | b;

endmodule
```

---

## Stage 2 — Verilator: Lint + Simulation + Waveform

**C++ Testbench** (`tb_or_gate.cpp`):
```cpp
#include "Vor_gate.h"
#include "verilated.h"
#include "verilated_vcd_c.h"

int main(int argc, char **argv)
{
    Verilated::commandArgs(argc, argv);

    Vor_gate *top = new Vor_gate;

    Verilated::traceEverOn(true);
    VerilatedVcdC *tfp = new VerilatedVcdC;
    top->trace(tfp, 99);
    tfp->open("wave.vcd");

    int time = 0;

    // Test 1 : 0 OR 0
    top->a = 0; top->b = 0; top->eval(); tfp->dump(time++);
    printf("A=%d B=%d Y=%d\n", top->a, top->b, top->y);

    // Test 2 : 0 OR 1
    top->a = 0; top->b = 1; top->eval(); tfp->dump(time++);
    printf("A=%d B=%d Y=%d\n", top->a, top->b, top->y);

    // Test 3 : 1 OR 0
    top->a = 1; top->b = 0; top->eval(); tfp->dump(time++);
    printf("A=%d B=%d Y=%d\n", top->a, top->b, top->y);

    // Test 4 : 1 OR 1
    top->a = 1; top->b = 1; top->eval(); tfp->dump(time++);
    printf("A=%d B=%d Y=%d\n", top->a, top->b, top->y);

    tfp->close();
    delete top;
    delete tfp;
    return 0;
}
```

**Commands:**
```bash
# Compile (generates C++ model of the design)
verilator --cc --exe --trace or_gate.v tb_or_gate.cpp

# Build
make -C obj_dir -f Vor_gate.mk

# Run
./obj_dir/Vor_gate
```

**Expected Output:**
```
A=0 B=0 Y=0
A=0 B=1 Y=1
A=1 B=0 Y=1
A=1 B=1 Y=1
```

**View Waveform:**
```bash
gtkwave wave.vcd
```

---

## Stage 3 — Yosys: Standalone Synthesis + Netlist Visualization

```tcl
yosys

read_verilog or_gate.v
hierarchy -top or_gate
proc
opt
fsm
opt
memory
opt
techmap
opt

# (or, shortcut for the block above)
# synth -top or_gate

stat
write_json or_gate.json
exit
```

**Back in Linux terminal — convert netlist JSON to SVG schematic:**
```bash
netlistsvg or_gate.json -o or_gate.svg
sed -i 's#<style>#<rect width="100%" height="100%" fill="white"\/><style>#' or_gate.svg
xdg-open or_gate.svg
```

**Files generated:**
```
Project/
├── or_gate.v          ← RTL
├── or_gate.json       ← Synthesized netlist
├── or_gate.svg        ← Netlist schematic
```

> Note: This is a **standalone** Yosys synthesis check, separate from the synthesis step that runs automatically inside the OpenLane flow (Stage 4).

---

## Stage 4 — OpenLane: Full Automated RTL-to-GDSII Flow

**Project structure:**
```
OpenLane/
├── designs/
│   └── and_gate/
│       ├── config.json
│       └── src/
│           └── and_gate.v
├── flow.tcl
└── docker/
```

**RTL** (`designs/and_gate/src/and_gate.v`):
```verilog
module and_gate(
    input A,
    input B,
    output Y
);

assign Y = A & B;

endmodule
```

**Config** (`designs/and_gate/config.json`):
```json
{
    "DESIGN_NAME": "and_gate",

    "VERILOG_FILES": [
        "dir::src/and_gate.v"
    ],

    "CLOCK_PORT": null,
    "CLOCK_PERIOD": 10,

    "FP_SIZING": "absolute",
    "DIE_AREA": "0 0 100 100"
}
```

**Start Docker:**
```bash
make mount
```

**Run complete flow (non-interactive):**
```bash
./flow.tcl -design and_gate
```

**OR run interactively (step-by-step, recommended for learning/debug):**
```bash
./flow.tcl -interactive
package require openlane 0.9
prep -design and_gate

run_synthesis
run_floorplan
run_placement
run_cts
run_routing
run_lvs
run_magic_drc
```

### What happens inside the flow (stage-by-stage)

```
RTL
 ↓
Verilator Lint
 ↓
Synthesis (Yosys)
 ↓
Static Timing Analysis
 ↓
Floorplanning
 ↓
IO Placement
 ↓
Tap Cell Insertion
 ↓
PDN Generation
 ↓
Global Placement
 ↓
Detailed Placement
 ↓
CTS
 ↓
Placement Optimization
 ↓
Global Routing
 ↓
Detailed Routing
 ↓
Parasitic Extraction
 ↓
Multi-Corner STA
 ↓
IR Drop Analysis
 ↓
Magic GDS Generation
 ↓
KLayout GDS Generation
 ↓
XOR Check
 ↓
SPICE Extraction
 ↓
Powered Verilog
 ↓
LVS
 ↓
Magic DRC
 ↓
Antenna Check
 ↓
ERC
 ↓
Final Reports
 ↓
Final GDSII
```

### OpenLane step numbers (for reference in logs/reports)

| Step | Process |
|---|---|
| 4 | Synthesis |
| 5 | STA |
| 6 | Floorplan |
| 7 | IO Placement |
| 8 | Tap/Decap |
| 9 | PDN |
| 10 | Global Placement |
| 11 | STA |
| 12 | Placement Optimization |
| 13 | Detailed Placement |
| 14 | STA |
| 15 | CTS |
| 16 | STA |
| 17 | CTS Optimization |
| 18 | Routing Optimization |
| 19 | STA |
| 20 | Timing Optimization |
| 21 | STA |
| 22 | Global Routing |
| 23 | Write Netlist |
| 24 | STA |
| 25 | Fill Insertion |
| 26 | Detailed Routing |
| 27 | Wire Length Check |
| 28 | SPEF Extraction |
| 29 | MC STA |
| 30 | SPEF Extraction |
| 31 | MC STA |
| 32 | SPEF Extraction |
| 33 | MC STA |
| 34 | STA |
| 35 | IR Drop |
| 36 | Magic GDS |
| 37 | KLayout GDS |
| 38 | XOR |
| 39 | SPICE Extraction |
| 40 | Powered DEF/Verilog |
| 41 | Write Verilog |
| 42 | LVS |
| 43 | Magic DRC |
| 44 | Antenna Check |
| 45 | ERC |

### Important directories

```
runs/
├── logs/       → synthesis, placement, routing, CTS, signoff logs
├── reports/    → metrics.csv, timing reports, wire length, power reports
├── results/    → intermediate results per stage (incl. results/routing/*.def)
└── tmp/
```

### Final result files (`results/final/`)
```
and_gate.gds
and_gate.def
and_gate.v
and_gate.spice
and_gate.mag
and_gate.lef
```

---

## Stage 5 — OpenROAD GUI: View the Routed Layout

Once OpenLane finishes routing, load the `.def` result directly in OpenROAD's GUI:

```bash
openroad -gui
```

**In the TCL command box at the bottom of the GUI, enter one at a time:**
```tcl
read_lef $::env(PDK_ROOT)/sky130A/libs.ref/sky130_fd_sc_hd/techlef/sky130_fd_sc_hd__min.tlef
read_lef $::env(PDK_ROOT)/sky130A/libs.ref/sky130_fd_sc_hd/lef/sky130_fd_sc_hd.lef
read_db designs/led_blink/runs/RUN_2026.07.29_07.14.15/results/routing/led_blink.odb
gui::fit
```
> Swap the `read_def` path with your own design's run folder + timestamp (found under `runs/<RUN_TIMESTAMP>/results/routing/`).

If everything loads correctly, you'll see the fully routed layout.

---

## Stage 6 — Signoff Tools: Magic / KLayout / Netgen

**KLayout — open final GDS:**
```bash
klayout results/final/and_gate.gds
```

**Magic — open final layout:**
```bash
magic results/final/and_gate.mag
```

**Verilator (repeat, for and_gate testbench):**
```bash
verilator --cc and_gate.v --exe tb_and_gate.cpp
make -C obj_dir -f Vand_gate.mk
./obj_dir/Vand_gate
```

---

## Reference Diagrams

**Physical Design Flow**
```
RTL → Generic Netlist → Technology Mapping → Floorplan → Placement
    → CTS → Routing → Extraction → Timing → DRC → LVS → GDSII
```

**Tool Verification Chain**
```
Verilog → Verilator → Yosys → OpenROAD → Magic → KLayout → Netgen → Final GDS
```

**Full Learning Path**
```
Verilog → Simulation → Synthesis → Floorplanning → Placement → CTS
        → Routing → STA → Parasitic Extraction → Power Analysis
        → DRC → LVS → GDSII → Tapeout
```

---

## Cheat Sheet — All Commands in One Place

```bash
# ── Verilator ──────────────────────────────────────────────
verilator --cc --exe --trace or_gate.v tb_or_gate.cpp
make -C obj_dir -f Vor_gate.mk
./obj_dir/Vor_gate
gtkwave wave.vcd

# ── Yosys (standalone synthesis) ──────────────────────────
yosys
  read_verilog or_gate.v
  hierarchy -top or_gate
  synth -top or_gate
  stat
  write_json or_gate.json
  exit
netlistsvg or_gate.json -o or_gate.svg
xdg-open or_gate.svg

# ── OpenLane (full flow) ──────────────────────────────────
make mount
./flow.tcl -design and_gate
# or interactive:
./flow.tcl -interactive
  package require openlane 0.9
  prep -design and_gate
  run_synthesis
  run_floorplan
  run_placement
  run_cts
  run_routing
  run_lvs
  run_magic_drc

# ── OpenROAD (view layout) ────────────────────────────────
openroad -gui
  read_lef <tech.tlef>
  read_lef <cells.lef>
  read_def <design.def>
  gui::fit

# ── Signoff viewers ────────────────────────────────────────
klayout results/final/and_gate.gds
magic results/final/and_gate.mag

# ── Common Linux commands used throughout ─────────────────
pwd ls cd mkdir cp mv rm cat nano grep find head tail
```
3d view 
linux/GDS3D -p techfiles/sky130.txt -i ~/OpenLane/designs/clk_divider/runs/RUN_2026.07.29_05.42.48/results/final/gds/clk_divider.gds
drs report
magic designs/led_blink/runs/RUN_2026.07.29_07.14.15/results/final/mag/led_blink.mag
