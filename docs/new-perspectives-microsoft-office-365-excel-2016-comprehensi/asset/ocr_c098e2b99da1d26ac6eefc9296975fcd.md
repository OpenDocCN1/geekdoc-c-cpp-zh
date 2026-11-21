# Creating Custom Formats

TIP
Any custom format you create is stored only in the workbook in which it was created. To use it in another workbook, you must reenter it.

Excel supplies a generous collection of formats and styles to improve the appearance and readability of worksheets. However, sometimes you will need a format and style to accommodate a specific requirement. In these cases, you can create your own formats, called custom formats. Custom formats use format codes, a series of symbols, to describe exactly how Excel should display a number, date, time, or text string. You can use format codes to display text strings and spaces and determine how many decimal places to display in a cell.

# Creating a Custom Number Format

Each number is composed of digits. In displaying these digits, Excel makes special note of insignificant zeros, which are zeros whose omission from the number does not change the number’s value. For example, the number 0.1 is displayed in the General number format, but changes to 0.10 when the cell is formatted as a number. To format a value, Excel uses the placeholders shown in Figure A-11 to represent individual digits.

# Figure A-11 Description of digit placeholders

| Placeholder | Description |
|---|---|
| # | Displays only significant digits; insignificant zeros are omitted |
| 0 (zero) | Displays significant digits as well as insignificant zeros |
| ? | Replaces insignificant zeros with spaces on either side of the decimal point so that decimal points align when formatted with a fixed-width font, such as Courier |

A custom format can use combinations of these placeholders. For example, the custom format #.00 displays the value 8.9 as 8.90. If a value has more digits than placeholders in the custom format, Excel rounds the value to match the number of placeholders. Thus, the value 8.938 formatted with the custom format #.## is displayed as 8.94. Figure A-12 shows how the same series of numbers appears with different custom number formats.

# Figure A-12 Examples of digit placeholders

| Cell Value | #.## | 0.00 | ?.?? | #.#0 |
|---|---|---|---|---|
| 0.57 | .57 | 0.57 | .57 | .57 |
| 123.4 | 123.4 | 123.40 | 123.4 | 123.40 |
| 3.45 | 3.45 | 3.45 | 3.45 | 3.45 |