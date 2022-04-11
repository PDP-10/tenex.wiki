The original TENEX tape backup program is called Mini-Dumper or just DUMPER.  It was written by Ray Tomlinson April 1971, in FAIL assembly language.  The oldest version on record is from December 1971, and the newest is from February 1982.  There is also a more elaborate program called BSYS, written at Stanford.

(As a historical aside, the Mini-Dumper user interface was considered atrocious which inspired making a command line library similar to the EXEC facility.  This was later moved inside the TOPS-20 monitor.)

The tape format is an older version of what TOPS-20 DUMPER uses.

### OVERVIEW

Overview of tape format.

### RECORD TYPES

| Record Type | Number
| --- | ---
| Data | 0
| Saveset header | 1
| File header | 2
| File trailer | 3
| Saveset trailer | 4
| User directory | 5
