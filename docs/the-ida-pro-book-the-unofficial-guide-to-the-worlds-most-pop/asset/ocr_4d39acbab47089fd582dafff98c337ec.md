```
```
HEADER:00400000  __ImageBase    db  4Dh ; M
HEADER:00400001                 db  5Ah ; Z
HEADER:00400002                 db  90h ; É
HEADER:00400003                 db  0
HEADER:00400004                 db  3
HEADER:00400005                 db  0
HEADER:00400006                 db  0
HEADER:00400007                 db  0
HEADER:00400008                 db  4
HEADER:00400009                 db  0
HEADER:0040000A                 db  0
HEADER:0040000B                 db  0
HEADER:0040000C                 db  0FFh
HEADER:0040000D                 db  0FFh
HEADER:0040000E                 db  0
HEADER:0040000F                 db  0
```
```

As this file is formatted here, you would need some PE file reference documentation to help you make sense of each of the data bytes. By using structure templates, IDA can format these bytes as an IMAGE_DOS_HEADER, making the data far more useful. The first step is to add the standard IMAGE_DOS_HEADER as detailed above (you could add the IMAGE_NT_HEADERS structure while you are at it). The second step is to convert the bytes beginning at __ImageBase into an IMAGE_DOS_HEADER structure using Edit ▸ Struct Var (Alt+Q). This results in the reformatted display shown here:

```
```
HEADER:00400000  __ImageBase  IMAGE_DOS_HEADER <5A4Dh, 90h, 3, 0, 4, 0, 0FFFFh, 0, 088h, \
HEADER:00400000                 0, 0, 0, 40h, 0, 0, 0, 0, 0, 80h>
HEADER:00400040  db 0Eh
```
```

As you can see, the first 64 (0x40) bytes in the file have been collapsed into a single data structure, with the type noted in the disassembly. Unless you possess encyclopedic knowledge of this particular structure, though, the meaning of each field may remain somewhat cryptic. We can take this operation one step further, however, by expanding the structure. When a structured data item is expanded, each field is annotated with its corresponding field name from the structure definition. Collapsed structures can be expanded using the plus key (+) on the numeric keypad. The final version of the listing follows:

```
```
HEADER:00400000  __ImageBase    dw  5AA4Dh          ; e_magic
HEADER:00400000                 dw  90h             ; e_cblp
HEADER:00400000                 dw  3               ; e_cp
HEADER:00400000                 dw  0               ; e_crlc
HEADER:00400000                 dw  4               ; e_cparhdr
HEADER:00400000                 dw  0               ; e_minalloc
HEADER:00400000                 dw  0FFFFh          ; e_maxalloc
HEADER:00400000                 dw  0               ; e_ss
HEADER:00400000                 dw  088h            ; e_sp
HEADER:00400000                 dw  0               ; e_csum
HEADER:00400000                 dw  0               ; e_ip
```
```