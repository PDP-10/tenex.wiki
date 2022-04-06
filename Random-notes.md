See here for 1972 build instructions.  They don't fully apply to sources here; even our 1.28 version is different.
http://www.bitsavers.org/pdf/bbn/tenex/MonitorTechSummary_Feb72.pdf

---

There are many script files with hints how to assemble TENEX, e.g. ASSAIC.CMD, LOD10X.RUN, etc.

---

The files STENEX.MAC and PROLOG.MAC should be assembled to produce universal files.  However, they don't have any END statement, and STENEX even lacks the UNIVERSAL directive.  I found a clue in the file SYSSTENEX.RUN.  It says it should be assembled like `TTY:,STENEX,TTY:`.  The first TTY: input should be `UNIVERSAL` and optionally some parameters.  The second input should be `END`.  Presumably PROLOG should also be assembled similarly.  Maybe `PARAMS,PROLOG,TTY:` and enter `END`.

---

\<134-TENEX>PARAMS.MAC uses `.DIRECTIVE XSRCVN`, which is not supported by any MACRO version I have found.""

I will focus on \<133-TENEX> for now.  But it would also be possible to just remove XSRCVN; it doesn't seem to be used for anything really.

---

TENEX uses the `ORG` pseudo-op.  DEC MACRO has `.ORG`.  As luck would have it MACRO.10X *does* have `ORG`, so hopefully that's the version to use.  It doesn't have `.DIRECTIVE XSRCVN` though.

Another BBN vs DEC incompatibility: `ASSIGN` vs `.ASSIGN`.  \<CUSPS>MACRO.MAC has `ASSIGN`.

---

MACRO.10X is damaged: look for `^L^L^L^L` to find gaps in the file.  But \<CUSPS>MACRO.MAC is newer, and assembles cleanly.  It claims to have `;FIXES TO MAKE IT TENEX COMPATABLE`.

By diffing and comparing MACRO.10X and \<CUSPS>MACRO.MAC it's possible to fill those gaps.  But CUSPS is newer anyway and seem to do quite well so far.

---

\<CUSPS>MACRO will not assemble PAGEM.MAC: `? PA1050: ILLEGAL INSTRUCTION 0,,0 AT USER 24164`

---

IMPDV complains about undefined symbols: ASNSX1, ASNSX2, NTWZX1, SNDIX1, SNDIX2, SNDIX3, SNDIX4, SNDIX5, SQX1, SQX2.  They should be defined by STENEX.

DSK,DSKPAK, *many* undefined symbols.  They seem to be in DSKPAK though.

DEVICE, DIRECT: undefined symbols found in STENEX.

---

Assembling with \<CUSPS>MACRO, as per the order in \<133-TENEX>ASSAIC.CMD.  Running on TOPS-20 V3A, but the host shouldn't matter much.

- [x] STENEX=TTY:,STENEX,TTY:
- [x] PROLOG=PARAMS.AI,PROLOG
- [x] VERSIO=VERSIO,SYSNAM
- [x] LDINIT
- [ ] SCHED - undefined symbol.
- [ ] PAGEM - **crash**.
- [x] PISRV
- [x] SWPMON
- [x] FORKS
- [x] TTYSRV
- [ ] IMPDV - undefined symbols.
- [ ] DSK - undefined symbols.
- [x] FILEDE=PARAMS.AI,FILE
- [x] PSDOTY
- [ ] DEVICE - undefined symbols.
- [ ] DIRECT - undefined symbols.
- [x] FREE
- [x] FUTLII
- [ ] GTJFN - undefined macros: `RFCOC`, `RFMOD`, `SFMOD`.
- [ ] IO - undefined macros: `IIC`, `DISMS`.
- [ ] JSYS - errors.
- [ ] LOOKUP - undefined symbols: `GJFX25`, `GJFX26`, `GJFX32`.
- [ ] DECTAP
- [ ] MAGTAP
- [ ] DISC
- [ ] FILINI
- [ ] FILTTY
- [x] HOSTS
- [ ] LINEPR
- [ ] PDP15
- [ ] TV
- [ ] NETWRK
- [x] NIL
- [ ] PTP: undefined symbols: `OPNX8`, `OPNX9`.
- [ ] PTR: undefined symbols: `OPNX8`, `OPNX9`.
- [x] STRING
- [x] POSTLD

---

Making sense of the LOAD @-file, e.g. \<134-TENEX>ASSCL.CMD.

`/` starts a switch parsed by LOAD.  `%` starts a switch passed to LINK.

- `/LINK` - "Obsolete".  Says to use LINK-10?
- `%/NOINIT/` - Prevents loading of LINK's initial global symbol table (JOBDAT).
- `/MAP:MAP` - Produce `MAP.MAP` loader map file.
- `%/SYMSEG:L/` - Places the symbol table in the low segment.
- `%/SET:.LOW.:200/` - Sets low segment location pointer.
- `/MACRO` - Use MACRO to compile source files.
- `%/NOLOCALS/` - Do no include local symbols in the symbol table.
- `%/CORE:80K/` - Initial low segment size is 80K.
- `/COMPILE` - Compile source files even if .REL files exist and are newer.
- `%/SET:.LOW.:RESMA0/` - Sets low segment location pointer.
- `%/LOCALS/` - Includes local symbols from a module in the symbol table.
- `%/SEGMENT:HIGH/` - Load into high segment.
- `%/NOSYSLIB/` - Prevents searching system libraries.
- `%/SEGMENT:LOW/` - Load into low segment.
- `%/SEGMENT:DEFAULT/` - Load into both? segments?

---

The `LOD10X.RUN` script is for RUNFIL.  It starts `CCL` which does `LOAD @ASSCL.CMD`.  The `CMD` file is interpreted by `CCL`.