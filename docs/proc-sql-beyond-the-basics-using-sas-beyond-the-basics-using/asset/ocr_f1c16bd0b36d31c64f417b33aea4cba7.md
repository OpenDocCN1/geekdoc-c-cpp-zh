# INVENTORY TABLE

The INVENTORY table contains customer inventory information consisting of computer hardware and software products. The Inventory table contains no historical data. As inventories are replenished, the old quantity is overwritten with the new quantity. A description of each column in the Inventory table follows.

# Table 1.8: Description of Columns in the Inventory Table

| PRODNUM | Unique number identifying product. |
| MANUNUM | Unique number identifying the manufacturer. |
| INVENQTY | Number of units of product in stock. |
| ORDDATE | Date product was last ordered. |
| INVENCST | Cost of inventory in customer's stock room. |

# INVOICE TABLE

The INVOICE table contains information about customers who purchased products. Each invoice is uniquely identified with an invoice number. A description of each column in the Invoice table follows.

# Table 1.9: Description of Columns in the Invoice Table

| INVNUM | Unique number identifying the invoice. |
| MANUNUM | Unique number identifying the manufacturer. |
| CUSTNUM | Customer number. |
| PRODNUM | Product number. |
| INVQTY | Number of units sold. |
| INVPRICE | Unit price. |

# MANUFACTURERS Table

The MANUFACTURERS table contains companies who make computer hardware and software products. Two companies cannot have the same name. No historical data is kept in this table. If a company is sold or stops making computer hardware or software, then the manufacturer is dropped from the table. In the event that a manufacturer has an address change, the old address is overwritten with the new address. A description of each column in the Manufacturers table follows.