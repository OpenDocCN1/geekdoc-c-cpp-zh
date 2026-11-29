Let's begin by looking at a typical make file. Listing 17-2 contains a make file for the example help file. Note that you could create this file using the Microsoft Help Workshop. I've included features such as macros in this example that you may not want to include in a typical help file.

# Listing 17-2

```
[OPTIONS]
COMPRESS=12 Hall Zeck
ERRORLOG=HELP.LOG
LCID=0x409 0x0 0x0 ;English (United States)
REPORT=Yes
CONTENTS=CONTENTS
TITLE=Single Document Application Help File Example
COPYRIGHT=2001 Some Company
CITATION=Copyright 2001 - Some Company (Not for Distribution)
HLP=.\Sngl_Doc.hlp

[FILES]
.\Sample.rtf
.\Glossary.rtf

[MAP]
#include .\Resource\my.hm
CONTENTS=1        ; Main help file menu.
FORMAT_TOOLBAR=2  ; Format Toolbar explanation shortcut.
GLOSSARY=3        ; Glossary window shortcut.
HID_FORMAT_FONT=0x1E160; Added for ID_FORMAT_FONT in AFXRes.h file.

[WINDOWS]
; This is the Main window.
Maine="A Sample Help
File",(0,0,800,600),52484,(r14876671),(r12632256),f7

; The direct Glossary help window.
Glossary="A Sample Help File -
Glossary",(50,50,850,650),52484,(r14876671),(r12632256),f7

[CONFIG]
; Add a Glossary button to the display.
CB("glossary", "&Glossary", "JI ( 'SNGL_DOC.HLP>glossary',
`GLOSSARY' )")
; Add a jump to the controls bitmap button.
```