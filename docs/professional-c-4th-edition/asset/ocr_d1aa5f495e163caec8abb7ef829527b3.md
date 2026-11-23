| IF YOU DEFINE ... | ... THEN THE COMPILER GENERATES ... | ... AND YOU CAN CREATE AN OBJECT ... |
|---|---|---|
| [no constructors] | A default constructor<br>A copy constructor | With no arguments:<br>`SpreadsheetCell cell;`<br>As a copy of another object:<br>`SpreadsheetCell myCell(cell);` |
| A default constructor only | A copy constructor | With no arguments:<br>`SpreadsheetCell cell;`<br>As a copy of another object:<br>`SpreadsheetCell myCell(cell);` |
| A copy constructor only | No constructors | Theoretically, as a copy of another object.<br>Practically, you can't create any objects, because there are no non-copy constructors. |
| A single-argument or<br>multi-argument non-<br>copy constructor only | A copy constructor | With arguments:<br>`SpreadsheetCell cell(6);`<br>As a copy of another object:<br>`SpreadsheetCell myCell(cell);` |
| A default constructor<br>as well as a single-<br>argument or multi-<br>argument non-copy<br>constructor | A copy constructor | With no arguments:<br>`SpreadsheetCell cell;`<br>With arguments:<br>`SpreadsheetCell myCell(5);`<br>As a copy of another object:<br>`SpreadsheetCell anotherCell(cell);` |

Note the lack of symmetry between the default constructor and the copy constructor. As long as you don't define a copy constructor explicitly, the compiler creates one for you. On the other hand, as soon as you define any constructor, the compiler stops generating a default constructor.

As mentioned before in this chapter, the automatic generation of a default constructor and a default copy constructor can be influenced by defining them as explicitly defaulted or explicitly deleted.

> NOTE A final type of constructor is called a move constructor, which is required to implement move semantics. Move semantics can be used to increase performance in certain situations and is discussed in detail in Chapter 9.