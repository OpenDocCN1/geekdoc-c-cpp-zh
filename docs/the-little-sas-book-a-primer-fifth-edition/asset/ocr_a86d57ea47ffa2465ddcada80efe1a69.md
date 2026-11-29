# 2.8 Selected Informats

| | Informat | Definition | Width range | Default width |
|---|---|---|---|---|
| **Character** | | | | |
| | $CHAR$w | Reads character data—does not trim leading<br>or trailing blanks | 1–32,767 | 8 or length of variable |
| | $UPCASE$w | Converts character data to uppercase | 1–32,767 | 8 |
| | $w | Reads character data—trims leading blanks | 1–32,767 | none |
| **Date, Time, and Datetime¹** | | | | |
| | ANYDTDATEw | Reads dates in various date forms | 5–32 | 9 |
| | DATEw | Reads dates in form: ddmmmyy or<br>ddmmmyyyy | 7–32 | 7 |
| | DATETIMEw | Reads datetime values in the form:<br>ddmmmyy hh:mm:ss | 13–40 | 18 |
| | DDMMYYw | Reads dates in form: ddmmmyy or<br>ddmmmyyyy | 6–32 | 6 |
| | JULIANw | Reads Julian dates in form: yyyydd or<br>yyydd | 5–32 | 5 |
| | MMDDYYw | Reads dates in form: mmddyy or<br>mmddyyyy | 6–32 | 6 |
| | STIMERw | Reads time in form: hh:mm:ss.<br>ss (or mm: ss. ss, or ss.ss) | 1–32 | 10 |
| | TIMEw | Reads time in form: hh:mm:ss.<br>ss (or hh:mm) | 5–32 | 8 |
| **Numeric** | | | | |
| | COMMAw.d | Removes embedded commas and $, converts left<br>parentheses to minus sign | 1–32 | 1 |
| | COMMAXw | Like COMMAw.d but reverses role of<br>comma and period | 1–32 | 1 |
| | PERCENTw | Converts percentages to numbers | 1–32 | 6 |
| | w.d | Reads standard numeric data | 1–32 | none |