# 4.7 Selected Standard Formats

| Format | Definition | Width range | Default width |
| :--- | :--- | :--- | :--- |
| **Character** | | | |
| `$UPCASE`w. | Converts character data to uppercase | 1–32767 | Length of variable or 8 |
| `$`w. | Writes standard character data—does not trim leading blanks (same as `$CHAR`c.) | 1–32767 | Length of variable or 1 |
| **Date, Time, and Datetime** | | | |
| `DATE`w. | Writes SAS date values in form *ddmmyyy* or *dmmmyyyy* | 5–11 | 7 |
| `DATETIME`w.d | Writes SAS datetime values in form *dmmmyyyh:mm:ss.ss* | 7–40 | 16 |
| `DTDATE`w. | Writes SAS datetime values in form *ddmmyyy* or *dmmmyyyy* | 5–9 | 7 |
| `EURDFDD`w. | Writes SAS date values in form *dd.mm.yy* or *dd.mm.yyyy* | 2–10 | 8 |
| `JULIAN`w. | Writes SAS date values in Julian date form *yyddd* or *yyyymd* | 5–7 | 5 |
| `MMDDYY`w. | Writes SAS date values in form *mm/dd/yyyy* or *mm/ddyy* | 2–10 | 8 |
| `TIME`w.d | Writes SAS time values in form *hh:mm:ss.ss* | 2–20 | 8 |
| `WEEKDATE`w. | Writes SAS date values in form *day-of-week, month-name dd, yy,* or *yyyy* | 3–37 | 29 |
| `WORDDATE`w. | Writes SAS date values in form *month-name dd, yyyy* | 3–32 | 18 |
| **Numeric** | | | |
| `BEST`w. | SAS System chooses best format—default format for numeric data | 1–32 | 12 |
| `COMMA`w.d | Writes numbers with commas | 2–32 | 6 |
| `DOLLAR`w.d | Writes numbers with a leading $ and commas separating every three digits | 2–32 | 6 |
| `E`w. | Writes numbers in scientific notation | 7–32 | 12 |
| `EURO`w.d | Writes numbers with a leading € and periods separating every three digits | 2–32 | 6 |
| `PERCENT`w.d | Writes numeric data as percentages | 4–32 | 6 |
| `w`.d | Writes standard numeric data | 1–32 | none |