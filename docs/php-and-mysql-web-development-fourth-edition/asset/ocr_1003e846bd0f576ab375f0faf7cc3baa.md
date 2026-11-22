unique sequence numbers. That single choice has several consequences involving the data type, indexing, and the use of NULL:

+   - AUTO_INCREMENT is a column attribute that is best used with integer types. That immediately limits your choices to TINYINT through BIGINT.
+   - An AUTO_INCREMENT column is intended only for generating sequences of positive values, so you should define it as UNSIGNED.
+   - AUTO_INCREMENT columns must be indexed. Furthermore, to prevent duplicates in the column, the index must be unique, so you should define the column as a PRIMARY KEY or as a UNIQUE index.
+   - AUTO_INCREMENT columns must be NOT NULL. (If you omit NOT NULL, MySQL adds it automatically.)

All of this means you do not just define an AUTO_INCREMENT column like this:

```
mysql arbitrary_type AUTO_INCREMENT
```

You define it like this:

```
mysql integer_type UNSIGNED NOT NULL AUTO_INCREMENT,
PRIMARY KEY (mycol)
```

Or like this:

```
mysql integer_type UNSIGNED NOT NULL AUTO_INCREMENT,
UNIQUE (mycol)
```