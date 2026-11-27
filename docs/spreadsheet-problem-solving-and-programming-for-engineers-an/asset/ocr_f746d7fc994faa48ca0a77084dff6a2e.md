# 9.3 DEBUGGING VBA CODE

Changes to VBA programs are more common when we write them ourselves and don't rely on the Macro Recorder to generate the code, although occasionally it is necessary to edit recorded macros. To illustrate debugging techniques, we will introduce an example that includes transmitting values back and forth between Excel and VBA.

From Chapter 5, we repeat Figure 5.25 as Figure 9.14 here. The figure describes a cylindrical bin with a conical base, typical for storage of granular materials and includes the pertinent formulas. We will create formulas on the spreadsheet to compute the total volume and surface area of the bin, not including the lid, and then create a VBA Sub to replicate those.

Figure 9.15 shows the spreadsheet calculation including the formulas for an example set of bin dimensions. The calculations are broken down following the formulas in Figure 9.14, and then sums are used to compute the total volume and

![](bbox=[0.25, 0.36, 0.75, 0.56])

FIGURE 9.14 Cylindrical bin with conical base including dimensions and formulas. In addition, V = volume, and S = surface area.

| | A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | |
| 2 | Cylindrical Tank with Conical Base | | | | | | | | | |
| 3 | radius | 2.4 m | Vcyl | 72.4 m³ | Scyl | 60.0 m² | | | | |
| 4 | hcyl | 4 m | Vcon | 18.7 m³ | Scon | 29.9 m² | | | | |
| 5 | hcon | 3.1 m | Vtot | 91.1 m³ | Stot | 89.9 m² | | | | |
| 6 | | | | | | | | | | |
| 7 | | phi | | 37.7 degrees | | | | | | |

| | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|
| 3 | radius | 2.4 m | =Vcyl=PI()*radius^2*hcyl | m³ | =Scyl=2*PI()*radius*hcyl | m² | | | |
| 4 | hcyl | 4 m | =Vcon=PI()*radius^2*hcon/3 | m³ | =Scon=PI()*radius*SQRT(radius^2+hcon^2) | m² | | | |
| 5 | hcon | 3.1 m | =Vtot=Vcyl+Vcon | m³ | =Stot=Scyl+Scon | | | | |
| 6 | | | | | | | | | |
| 7 | | phi | =DEGREES(ATAN(radius/hcon)) | degrees | | | | | | |

FIGURE 9.15 Spreadsheet calculations and formulas for bin volume and surface area.