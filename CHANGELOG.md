# Changelog

## v1.2
- Real Z80 CPU fidelity pass:
  - Alternate register set with real `EXX` / `EX AF,AF'`
  - Block instructions: `LDI`, `LDD`, `LDIR`, `LDDR`, `CPI`, `CPD`, `CPIR`, `CPDR`
  - `ADC HL,ss`, `SBC HL,ss`, `LD (nn),BC/DE/SP`, `LD BC/DE/SP,(nn)`, `NEG`
  - Interrupts: `IFF1`/`IFF2`, `IM 0/1/2`, `RETN`/`RETI`, `I`/`R` registers, manual "fire interrupt" button, optional 50Hz auto-interrupt
  - Undocumented `IXH`/`IXL`/`IYH`/`IYL` half-registers
- Syntax-highlighted editor (mnemonics, directives, registers, numbers, strings, comments, labels)
- Full UI translation to English
- Header now shows author and version

## v1.1
- `IX`/`IY` index registers with `(IX+d)`/`(IY+d)` addressing
- Load/save source code as plain `.z80` text
- Memory-mapped screen, same layout as the ZX Spectrum 48K (pixel bitmap + color attributes)
- Export assembled code as raw binary (`.bin`) or Intel HEX (`.hex`) for ROM programmers

## v1.0
- Initial release: two-pass Z80 assembler, CPU emulator, register/flag/memory viewers, port-based console, step/run controls, built-in example programs
