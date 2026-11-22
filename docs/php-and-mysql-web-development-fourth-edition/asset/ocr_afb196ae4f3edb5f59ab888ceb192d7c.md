The following example demonstrates that you can retrieve ENUM values in either string or numeric form (which shows the numeric ordering of enumeration members and also that the NULL value has no number in the ordering):

```
```
mysql> CREATE TABLE e_table (e ENUM('Jane','Fred','Will','marcia'));
mysql> INSERT INTO e_table
    -> VALUES('Jane'),('Fred'),('Will'),('marcia'),(NULL);
mysql> SELECT e, e+0, e+1, e+3 FROM e_table;
+-------+------+------+------+
| e     | e+0  | e+1  | e+3  |
+-------+------+------+------+
| Jane  | 1    | 2    | 3    |
| Fred  | 2    | 3    | 4    |
| Will  | 3    | 4    | 5    |
| marcia| 4    | 5    | 6    |
| NULL  | NULL | NULL | NULL |
+-------+------+------+------+
```
```

You can compare ENUM members either by name or number:

```
```
mysql> SELECT e FROM e_table WHERE e='Will';
+------+
| e    |
+------+
| Will |
+------+
mysql> SELECT e FROM e_table WHERE e=3;
+------+
| e    |
+------+
| Will |
+------+
```
```

It is possible to define the empty string as a legal enumeration member, but this will only cause confusion. The string is assigned a non-zero numeric value, just as any other member listed in the definition. However, an empty string also is used for the error member that has a numeric value of 0, so it would correspond to two internal numeric element values. In the following example, assigning the illegal enumeration value 'x' to the ENUM column causes the error member to be assigned. This is distinguishable from the empty string member listed in the column definition only when retrieved in numeric form:

```
```
mysql> CREATE TABLE t (e ENUM('a','b','c'));
mysql> INSERT INTO t VALUES ('a'),(''),('b'),('x');
mysql> SELECT e, e+0 FROM t;
+------+------+
| e    | e+0  |
+------+------+
| a    | 1    |
```
```