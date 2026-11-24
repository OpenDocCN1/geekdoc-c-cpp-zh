names, and enumerated type names do not have to be distinct from each other or from variable or function names. However, enumeration identifiers do have to be distinct from variable names and from other enumeration identifiers defined within the same scope.

# 6.1 Functions

If a storage class is specified when a function is defined, it must be either static or extern. Functions that are declared as static can only be referenced from within the same file that contains the function. Functions that are specified as extern (or that have no class specified) can be called by functions from other files.

# 6.2 Variables

Table A.6 summarizes the various storage classes that can be used in declaring variables as well as their scope and methods of initialization.

| If Storage Class is | And Variable is declared | Then it can be referenced | And can be initialized with | Comments |
|---|---|---|---|---|
| static | Outside any BLOCK<br>Inside a BLOCK | Anywhere within the file<br>Within the BLOCK | Constant expression only | Variables are initialized only once at the start of program execution; values are retained through BLOCKs; default value is 0. |
| extern | Outside any BLOCK<br>Inside a BLOCK | Anywhere within the file<br>Within the BLOCK | Constant expression only | Variable must be declared in at least one place without the extern keyword, or in one place using the keyword extern and assigned an initial value. |
| auto | Inside a BLOCK | Within the BLOCK | Any valid expression | Variable is initialized each time the BLOCK is entered; no default value. |
| register | Inside a BLOCK | Within the BLOCK | Any valid expression | Assignment to register not guaranteed; varying restrictions on types of variables that can be declared; cannot take |