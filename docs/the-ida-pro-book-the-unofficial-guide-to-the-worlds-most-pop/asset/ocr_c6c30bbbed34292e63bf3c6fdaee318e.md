![](bbox=[0.24, 0.06, 0.6, 0.32])

*Figure 24-10: The Tracing Options dialog*

The Mark consecutive traced events with same IP option, when checked, causes consecutive trace events originating from the same instruction (*IP* here means *Instruction Pointer*) to be flagged with an equal sign. An example in which consecutive events can originate at the same instruction address occurs when the REP prefix is used in x86 programs. In order for an instruction trace to show each repetition at the same instruction address, the Log if same IP option must also be selected. Without this option selected, an instruction prefixed with REP is listed only once each time it is encountered.

The following listing shows a partial instruction trace using the default trace settings:

| Thread | Address | Instruction | Result |
| :--- | :--- | :--- | :--- |
| 1 | 00000150 | .text:sub_401320+17 rep movsb | ECX=00000000 ESI=0022FE24 EDI=0022FCF4 |
| | 00000150 | .text:sub_401320+19 pop esi | ESI=00000000 ESP=0022FCF4 |

Note that the movs instruction 1 is listed only once.

In the following listing, Log if same IP has been selected, resulting in each iteration of the rep loop being logged:

| Thread | Address | Instruction | Result |
| :--- | :--- | :--- | :--- |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000008 ESI=0022FE21 EDI=0022FC59 EFL=00010206 R=1= |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000008 ESI=0022FE22 EDI=0022FC6A |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000009 ESI=0022FE23 EDI=0022FC6B |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000008 ESI=0022FE24 EDI=0022FC6E |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000007 ESI=0022FE25 EDI=0022FCED |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000006 ESI=0022FE26 EDI=0022FCED |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000005 ESI=0022FE27 EDI=0022FCF1 |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000004 ESI=0022FE28 EDI=0022FCF0 |
| 000012AC | .text:sub_401320+17 rep movsb | ECX=00000003 ESI=0022FE29 EDI=0022FCF1 |

9. The REP prefix is an instruction modifier that causes certain x86 string instructions such as movs and scas to be repeated based on a count contained in the ECX register.