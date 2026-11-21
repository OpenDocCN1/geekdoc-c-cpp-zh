ix, iy, and iz for intermediate integer variables
fx, fy, and fz for intermediate floating-point variables

To summarize, use
**formal parameters** in a function declaration should only contain lowercase characters.
**auto variable** names should only contain lowercase characters.
**static variables** and **functions** should use the file/module name (or a portion of it) as a prefix and should use of upper/lowercase characters.
**extern variables** and **functions** should use the file/module name (or a portion of it) as a prefix and should use of upper/lowercase characters.

# A.4 Acronyms, Abbreviations, and Mnemonics

When creating names for variables and functions (identifiers), use acronyms (e.g., OS, ISR, and TCB), abbreviations (e.g., buf & doc), and mnemonics (e.g., clr, and cmp). The use of acronyms, abbreviations, and mnemonics allows an identifier to be descriptive while requiring fewer characters. Unfortunately, if acronyms, abbreviations, and mnemonics are not used consistently, they can add confusion. To ensure consistency, I have opted to create a list of acronyms, abbreviations, and mnemonics that I use in all my projects. The same acronym, abbreviation, or mnemonic is used throughout, after it is assigned. I call this list the Acronym, Abbreviation, and Mnemonic Dictionary, and the list for µC/OS-II is shown in Table A.1. As I need more acronyms, abbreviations, or mnemonics, I simply add them to the list.

# Table A.1 Acronyms, abbreviations, and mnemonics used in this book.

| Acronym, Abbreviation, or Mnemonic | Meaning |
| :--- | :--- |
| Addr | Address |
| Blk | Block |
| Chk | Check |
| Clr | Clear |
| Cnt | Count |
| CPU | Central Processing Unit |
| Ctr | Counter |
| Ctx | Context |
| Cur | Current |
| Del | Delete |
| Dly | Delay |