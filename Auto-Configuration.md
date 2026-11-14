# Auto Configuration

`autoConfiguration/nocGen.py` builds a ready-to-integrate NoC from a short JSON
description. You list the initiators and targets, their protocols, clock
domains, address maps and router placement; the generator produces a top level
module `noc<ProjectName>` that exposes **only** the initiator/target protocol
ports and one clock/reset pair per clock domain. Everything else (network
interfaces, clock-domain-crossing FIFOs, router-port sharing, protocol bridges
and the mesh) is instantiated and wired internally, so no knowledge of the NoC
internals is required.

## Running the generator

Requirements: Python 3.7+ (standard library only). To use the generated
project you also need Verilator (lint/sim), svlint (lint) and optionally Yosys
with the yosys-slang plugin (synthesis).

```sh
python3 autoConfiguration/nocGen.py <config.json> -o <outDir>
```

| Argument | Description |
| --- | --- |
| `<config.json>` | NoC description (see [Writing a JSON configuration](#writing-a-json-configuration)). |
| `-o`, `--out-dir` | Output project directory (created if missing). |

The configuration is validated before anything is written. On error the
generator prints `nocGen: error: <reason>` and exits with status 1, e.g.

```
nocGen: error: gridWidth must be an integer >= 2 (gridWidth N gives an NxN mesh)
nocGen: error: initiator 'dma': router must be an integer in [0, 3] (row-major: router = row * gridWidth + col)
nocGen: error: address overlap: sram [0x00000000-0x0000FFFF] and rom [0x00008000-0x00008FFF]
```

On success it prints a one line summary:

```
nocGen: wrote nocSensor to /path/out (3x3 mesh, 2 initiator(s), 3 target(s), apb); run make lint|sim|synth there
```

### Outputs

The output directory is a **self-contained project**; it does not reference
the networkOnChip repository after generation.

```
<outDir>/
  Makefile                lint, sim, synth, all, clean
  .svlint.toml            svlint rules used by `make lint`
  <config>.json           copy of the input configuration
  rtl/
    noc<ProjectName>.sv   generated top level (integrate this)
    noc<ProjectName>.f    file list: NoC library + bridges + top
    pa_noc.sv, noc.sv,    copies of the NoC library sources needed by the top
    mesh.sv, router.sv,
    ni*.sv, ...
  tb/
    tb_noc<ProjectName>.sv  generated self-checking testbench
    tb_noc<ProjectName>.f   testbench file list
    <protocol>SlaveModel.sv register-file slave model per target protocol
  synth/
    yosys.ys              generic Yosys synthesis script
```

To integrate the NoC into a design, compile `rtl/noc<ProjectName>.f` and
instantiate `noc<ProjectName>`.

| Make target | Description |
| --- | --- |
| `make lint` | Verilator `--lint-only -Wall` on the top plus svlint on `noc<ProjectName>.sv`. |
| `make sim` | Builds and runs the self-checking testbench (Verilator `--binary --timing`). |
| `make synth` | Generic Yosys synthesis of the top (`read_slang`). Log in `build/synth/yosys.log`. |
| `make all` | `lint`, `sim` and `synth`. |
| `make clean` | Removes `build/`. |

The testbench uses `--timing`, so the C++ compiler must support C++20
coroutines (GCC 10 or newer). Override it with `CXX` if the default compiler is
older, e.g. `make sim CXX=/path/to/gcc-15/bin/g++`. If the yosys-slang plugin
needs a newer libstdc++, set `YOSYS_SLANG_LIBSTDCPP=/path/to/libstdc++.so.6`.

### Generated top level

The header comment of `noc<ProjectName>.sv` records the mesh size, fabric
clock, the placement of every network interface and the resolved address map.

Port naming:

| Port | Description |
| --- | --- |
| `i_<clock>Clk`, `i_<clock>Arst_n` | One clock and active-low asynchronous reset per clock domain. The fabric clock domain is listed first. |
| `i_<name><Signal>` / `o_<name><Signal>` | Protocol ports of initiator/target `<name>`, e.g. `i_cpuPaddr`, `o_cpuPrdata`, `o_uartPsel`. |

Initiator ports are the *subordinate* side of the bus (connect your bus
manager to them); target ports are the *manager* side (connect your peripheral
to them).

| Protocol | Initiator ports | Target ports |
| --- | --- | --- |
| `apb` | `paddr pwdata pwrite pstrb psel penable` in, `pready pslverr prdata` out | `paddr pwdata pwrite pstrb psel penable` out, `pready pslverr prdata` in |
| `ahb` | `hsel haddr hwrite hsize htrans hwdata hready` in, `hreadyout hresp hrdata` out | `hsel haddr hwrite hsize htrans hwdata` out, `hrdata hready hresp` in |
| `axiLite` | AW/W/AR channels and `bready rready` in, `awready wready arready` and B/R channels out | the mirror image |

Internally the generator decides:

* **Mesh size**: `gridWidth` x `gridWidth` routers.
* **Clock-domain crossing**: a `cdcNiBridge` is inserted for every initiator or
  target whose clock differs from `fabricClock`. The mesh runs on the fabric
  clock.
* **Router sharing**: when several network interfaces are placed on the same
  router they share its port through `niRouterPort`, each with its own NI ID.
* **Protocol conversion**: if every initiator and target uses the same
  protocol, native NIs are used. If protocols are mixed, every request is
  tagged with its initiator's protocol opcode and every target is built from a
  `<protocol>TargetBridge` that converts it (see
  [Mixed protocols](https://github.com/tms4517/networkOnChip/wiki/Architecture#mixed-protocols-target-side-protocol-conversion)).
* **Address decode**: every initiator receives the full address map. An access
  that matches no region completes with an error (APB `PSLVERR`, AHB `HRESP`
  ERROR, AXI `DECERR`) and is not forwarded into the mesh.

## Writing a JSON configuration

A configuration is a single JSON object with these keys (unknown keys are
rejected):

| Key | Type | Description |
| --- | --- | --- |
| `projectName` | string `[A-Za-z][A-Za-z0-9]*` | Top level is named `noc` + `projectName` with the first letter capitalised, e.g. `"Sensor"` -> `nocSensor`. |
| `gridWidth` | integer >= 2 | Mesh width. `2` gives a 2x2 mesh with 4 routers, `3` a 3x3 mesh with 9 routers. |
| `fabricClock` | string (lowerCamelCase) | Clock domain the mesh runs on. It may be shared with initiators/targets or be a dedicated domain. |
| `initiators` | non-empty list | Bus managers that issue requests into the NoC. |
| `targets` | non-empty list | Peripherals that receive requests from the NoC. |

Each initiator and target is an object:

| Key | Required for | Description |
| --- | --- | --- |
| `name` | both | Unique lowerCamelCase identifier; used as the port prefix. |
| `protocol` | both | `apb`, `ahb` or `axiLite` (32-bit address and data, single-beat). |
| `clock` | both | Clock domain name (lowerCamelCase). Every distinct name becomes an `i_<clock>Clk` / `i_<clock>Arst_n` port pair. |
| `router` | both | Router to attach to, as a row-major index in `[0, gridWidth*gridWidth - 1]`: `router = row * gridWidth + col`. |
| `addressMap` | targets only | Non-empty list of regions. Each region has `base` plus exactly one of `end` (inclusive) or `size`. |

Router numbering for `"gridWidth": 3`:

```
          col 0  col 1  col 2
row 0       0      1      2
row 1       3      4      5
row 2       6      7      8
```

Addresses may be JSON integers or strings in any Python integer format;
underscores are allowed for readability (`"0x4000_0000"`, `"0x1000"`, `65536`).
Every region must fit in the 32-bit address space and regions must not
overlap, including regions of different targets. A target may own several
non-contiguous regions.

Rules and limitations:

* Names must be unique across initiators and targets and must not start with
  `router`, `niToRouter` or `routerToNi`, nor be `noc`.
* Any number of initiators and targets may share a router when all of them use
  the **same** protocol. With **mixed** protocols, each router may host at most
  one initiator or target (the target bridges do not support NI IDs).
* Transfers are single-beat; AHB bursts and AXI bursts are not supported.

Template:

```json
{
  "projectName": "MyChip",
  "gridWidth": 2,
  "fabricClock": "fabric",
  "initiators": [
    {"name": "cpu", "protocol": "axiLite", "clock": "cpu", "router": 0}
  ],
  "targets": [
    {
      "name": "sram",
      "protocol": "axiLite",
      "clock": "fabric",
      "router": 3,
      "addressMap": [{"base": "0x0000_0000", "size": "0x1_0000"}]
    }
  ]
}
```

## Example: singleProtocol.json

[`autoConfiguration/examples/singleProtocol.json`](https://github.com/tms4517/networkOnChip/blob/main/autoConfiguration/examples/singleProtocol.json)
describes an APB-only sensor subsystem with two processors, three peripherals
and three clock domains:

```json
{
  "projectName": "Sensor",
  "gridWidth": 3,
  "fabricClock": "fabric",
  "initiators": [
    {"name": "cpu", "protocol": "apb", "clock": "cpu", "router": 0},
    {"name": "dsp", "protocol": "apb", "clock": "fabric", "router": 0}
  ],
  "targets": [
    {
      "name": "sram",
      "protocol": "apb",
      "clock": "fabric",
      "router": 4,
      "addressMap": [{"base": "0x0000_0000", "end": "0x0000_FFFF"}]
    },
    {
      "name": "timer",
      "protocol": "apb",
      "clock": "peripheral",
      "router": 5,
      "addressMap": [
        {"base": "0x4000_0000", "size": "0x100"},
        {"base": "0x4000_1000", "size": "0x100"}
      ]
    },
    {
      "name": "gpio",
      "protocol": "apb",
      "clock": "peripheral",
      "router": 5,
      "addressMap": [{"base": "0x4001_0000", "size": "0x1000"}]
    }
  ]
}
```

Generate, lint and simulate it:

```sh
python3 autoConfiguration/nocGen.py autoConfiguration/examples/singleProtocol.json -o build/sensor
cd build/sensor
make lint
make sim
```

### What the generator derives

* **Top level**: `rtl/nocSensor.sv`, module `nocSensor`.
* **Mesh**: `"gridWidth": 3` gives a 3x3 mesh. Routers 0, 4 and 5 are used,
  i.e. (row, col) = (0, 0), (1, 1) and (1, 2); the other six routers are tied
  off.
* **Placement**: `cpu` and `dsp` share router 0, and `timer` and `gpio` share
  router 5. Two NIs per router means `MAX_NI_PER_ROUTER = 2`, so an
  `niRouterPort` is instantiated on each used router and every NI gets an NI ID
  in order of appearance (initiators first):

  ```
  router 0 (0, 0): NI 0 cpu  (APB initiator, clock cpu)
                   NI 1 dsp  (APB initiator, clock fabric)
  router 4 (1, 1): NI 0 sram (APB target, clock fabric)
  router 5 (1, 2): NI 0 timer (APB target, clock peripheral)
                   NI 1 gpio  (APB target, clock peripheral)
  ```

* **Clock domains**: `fabric`, `cpu` and `peripheral`. `dsp` and `sram` run on
  the fabric clock and need no crossing; `cpu`, `timer` and `gpio` each get a
  `cdcNiBridge` (`u_cpuCdc`, `u_timerCdc`, `u_gpioCdc`).
* **Protocols**: everything is APB, so native `niApbInitiator`/`niApbTarget`
  NIs are used and no opcode or bridge is needed.
* **Address map** (given to both initiators; `size` is converted to an
  inclusive end):

  ```
  0x00000000 - 0x0000FFFF : sram
  0x40000000 - 0x400000FF : timer
  0x40001000 - 0x400010FF : timer
  0x40010000 - 0x40010FFF : gpio
  ```

  Any other address, e.g. `0x0001_0000`, returns `PSLVERR`.

### Generated ports

```systemverilog
module nocSensor
( input  var logic        i_fabricClk
, input  var logic        i_fabricArst_n
, input  var logic        i_cpuClk
, input  var logic        i_cpuArst_n
, input  var logic        i_peripheralClk
, input  var logic        i_peripheralArst_n

  // cpu: APB initiator, router 0, clock cpu
, input  var logic [31:0] i_cpuPaddr
, input  var logic [31:0] i_cpuPwdata
, input  var logic        i_cpuPwrite
, input  var logic [3:0]  i_cpuPstrb
, input  var logic        i_cpuPsel
, input  var logic        i_cpuPenable
, output var logic        o_cpuPready
, output var logic        o_cpuPslverr
, output var logic [31:0] o_cpuPrdata

  // dsp: APB initiator ...   i_dspPaddr ... o_dspPrdata

  // sram: APB target, router 4, clock fabric
, output var logic [31:0] o_sramPaddr
, output var logic [31:0] o_sramPwdata
, output var logic        o_sramPwrite
, output var logic [3:0]  o_sramPstrb
, output var logic        o_sramPsel
, output var logic        o_sramPenable
, input  var logic        i_sramPready
, input  var logic        i_sramPslverr
, input  var logic [31:0] i_sramPrdata

  // timer, gpio: APB targets ...   o_timerPaddr ... i_gpioPrdata
);
```

Each processor's APB bus connects to its `i_<name>*`/`o_<name>*` ports, each
peripheral to its `o_<name>*`/`i_<name>*` ports, and each clock/reset pair to
the corresponding clock generator. The address `paddr` presented to a target
is the full 32-bit system address.

### Generated testbench

`tb/tb_nocSensor.sv` drives the three clocks at different frequencies and
attaches an `apbSlaveModel` register file to every target (word `i` resets to
a per-target base + `i`). Concurrently, each initiator in its own clock domain:

1. reads the base of every region and checks the reset value,
2. writes and reads back a word it alone owns in every region,
3. reads an unmapped address and expects `PSLVERR`.

```
=== 26/26 checks PASSED ===
```

A second example,
[`mixedProtocol.json`](https://github.com/tms4517/networkOnChip/blob/main/autoConfiguration/examples/mixedProtocol.json),
connects AXI4-Lite, AHB-Lite and APB initiators to one APB peripheral on a 2x2
mesh and exercises the protocol-conversion path (12/12 checks).
