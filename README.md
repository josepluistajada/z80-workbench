# Z80 Workbench

A single-file, in-browser **assembler + emulator** for the Zilog Z80 microprocessor — write Z80 assembly, assemble it, step or run it, and watch it execute on a register bank, a memory viewer, a port-based console, and a memory-mapped screen with the same layout as the ZX Spectrum 48K (256×192 px, 0x4000–0x57FF bitmap, 0x5800–0x5AFF color attributes).

No build step, no dependencies, no server — it's a single `index.html` file. Open it in any modern browser and you're editing and running Z80 code.

**Author:** jltajada@bhdyn.com
**Version:** v1.2

---

## Features

- **Two-pass Z80 assembler**: labels, `EQU`, `ORG`, `DB`/`DEFB`, `DEFM`, `DW`/`DEFW`, `DS`/`DEFS`, hex/decimal/binary literals, character literals
- **Full CPU emulation**, including:
  - All main 8-bit and 16-bit load, arithmetic, logic, and rotate/shift instructions
  - Index registers `IX`/`IY` with `(IX+d)`/`(IY+d)` addressing, including the undocumented `IXH`/`IXL`/`IYH`/`IYL` half-registers
  - `CB`-prefixed bit operations (`BIT`/`SET`/`RES`/rotates), also indexed via `(IX+d)`/`(IY+d)`
  - `ED`-prefixed instructions: block ops (`LDIR`/`LDDR`/`CPIR`/`CPDR`/`LDI`/`LDD`/`CPI`/`CPD`), `ADC HL,ss`/`SBC HL,ss`, `LD (nn),BC/DE/SP`, `LD BC/DE/SP,(nn)`, `NEG`, `IM 0/1/2`, `RETN`/`RETI`, `LD I,A`/`LD A,I`/`LD R,A`/`LD A,R`
  - A real alternate register set (`EXX`, `EX AF,AF'`)
  - Maskable interrupts: `IFF1`/`IFF2`, interrupt modes, a manual "fire interrupt" button, and an optional 50Hz auto-interrupt (like the ZX Spectrum's ULA)
- **Syntax-highlighted editor** (mnemonics, directives, registers, numbers, strings, comments, labels)
- **Memory-mapped screen**, byte-for-byte compatible with the ZX Spectrum's video layout (pixel bitmap + 32×24 color-attribute grid with ink/paper/bright/flash)
- **Port-based text console** (`OUT (1),A`) as an alternative/companion output
- **Step / run / stop**, adjustable run speed, execution trace, live register + flag display, memory viewer that follows the program counter
- **Load / save** source as plain `.z80` text
- **Export assembled machine code** as raw binary (`.bin`) or **Intel HEX** (`.hex`) — ready to burn into an EPROM/flash chip with a real ROM programmer

## Quick start

1. Open `index.html` in a browser (or visit the GitHub Pages link below, once enabled).
2. Pick an example from the dropdown, or write your own Z80 assembly.
3. Click **Assemble**, then **Step** or **Run**.
4. Watch the registers, memory, console, and screen update live.

### Live demo

Once you push this repo to GitHub and enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root), it will be live at:

```
https://<your-username>.github.io/<repo-name>/
```

## Supported instruction set

See the collapsible "Supported instructions and limitations" panel at the bottom of the app for the full, up-to-date list. In short: essentially the entire documented Z80 instruction set, plus the undocumented `IXH`/`IXL`/`IYH`/`IYL` half-registers. Not implemented: I/O block instructions (`INI`/`OUTI`/`INIR`/`OTIR`...), `RRD`/`RLD`, and cycle-accurate timing (block instructions like `LDIR` execute as a single atomic step rather than being interruptible mid-instruction, unlike real hardware).

## Examples included

| File | Description |
|---|---|
| `examples/text-on-screen-8x8.z80` | Prints text on the memory-mapped screen using a full 8×8 bitmap font (public-domain `unscii-8`), with reusable `PRINT_CHAR`/`PRINT_STRING` routines |
| `examples/text-on-screen-4x5.z80` | Same idea with a compact, hand-drawn 4×5 font |

The app itself also ships with several built-in examples (hello world, loops, Fibonacci, indexed addressing, screen mosaics, and a CPU-fidelity showcase using `EXX`/`LDIR`/interrupts) accessible from the dropdown at the top.

## Project structure

```
.
├── index.html              # the entire app: assembler, CPU, and UI in one file
├── examples/                # extra .z80 programs you can load with the "Load" button
│   ├── text-on-screen-8x8.z80
│   └── text-on-screen-4x5.z80
├── LICENSE
└── README.md
```

## Why a single HTML file?

So it's trivially easy to share, fork, and self-host: no `npm install`, no build pipeline, no server required. Clone it, double-click `index.html`, done.

## Contributing

Issues and pull requests are welcome — in particular:
- I/O block instructions (`INI`/`OUTI`/`INIR`/`OTIR`/`IND`/`OUTD`/`INDR`/`OTDR`)
- `RRD`/`RLD`
- Cycle-accurate timing (T-states) and mid-instruction-interruptible block ops
- A memory-mapped keyboard (port 0xFE, like the real Spectrum)
- Beeper sound via the Web Audio API

## License

MIT — see [LICENSE](LICENSE).
