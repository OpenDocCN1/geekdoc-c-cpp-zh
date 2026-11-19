
To demonstrate the use of the input mask, we present a short application that permits the user to specify the characters of the input mask and then see how the input is restricted. Example 14.1 shows the class definition.

### EXAMPLE 14.1 src/validate/inputmask/masktestform.h

```
[ . . . ]
class MaskTestForm : public QWidget {
 Q_OBJECT
public:
 MaskTestForm();
public slots:
 void showResult();
 void installMask();
 void again();
private:
 QLineEdit* m_InputMask;
 QLineEdit* m_StringEntry;
 QLabel* m_Result;
 void setupForm();
};
[ . . . ]
```

In Example 14.2 we implement the class.

### EXAMPLE 14.2 src/validate/inputmask/masktestform.cpp

```
[ . . . ]
MaskTestForm::MaskTestForm() : m_InputMask(new QLineEdit),
 m_StringEntry(new QLineEdit), m_Result(new QLabel) {
 setupForm();
 move(500, 500); /*Start in mid screen (approx. */
}

void MaskTestForm::setupForm() {
 setWindowTitle("Mask Test Demo");
 QPushButton* againButton = new QPushButton("Another Input Mask", this);
 QPushButton* quitButton = new QPushButton("Quit", this);
 QFormLayout *form = new QFormLayout(this);
 form->addRow("Mask String:", m_InputMask);
 form->addRow("Test Input: ", m_StringEntry);
 form->addRow("Result:", m_Result);
 connect(m_InputMask, SIGNAL(returnPressed()),
 	this, SLOT(installMask()));
 connect(m_StringEntry, SIGNAL(returnPressed()),
 	this, SLOT(showResult()));
{ . . . }
void MaskTestForm::installMask() {
	m_StringEntry->setInputMask(m_InputMask->text());
}
{ . . . }
```

Figure 14.1 shows a screenshot of the running application.

![](img/12fdd2321a174fc4308428425c32fe0d_467_0.png)

FIGURE 14.1 Input Masks

### 14.1.1 Exercises: Input Masks

- 1. Build and run the MaskTestForm application and use it to explore the following inputMask values:

  - a. AV99e77

  - b. \AV99e77

- 2. Provide an input mask that accepts the following (and use the form to test your answers):

  - a. Only valid Social Security numbers in the format 123-45-6789

  - b. Only Canadian postal codes in the format 2K3 Y4W (alternating numbers and letters)

  - c. Only U.S. Zip+4 codes in the format 02114-5678

  - d. Only U.S. phone numbers in the format (234)345-4567

  - e. Only U.S. phone numbers in the format 1-123-234-5678

- 3. Can you make the 1- at the beginning of the last U.S. phone number format optional (i.e., so that it also accepts phone numbers like 123-456-5678)?

### 14.2 Validators

Validators are objects that can be attached to input widgets (such as QLineEdit, QSpinBox, and QComboBox) to provide a general framework for checking user input. Qt has an abstract class named QValidator that establishes the interface for all built-in and custom validators.

Two of QValidator's concrete subclasses can be used for numeric range checking: QIntValidator and QDoubleValidator. There is also a concrete subclass that can be used for validating a string with a specified regular expression. We discuss regular expressions in the next section.

QValidator::validate() is a pure virtual method that returns one of the following enumerated values:

- Invalid—The expression does not satisfy the required conditions, and further input will not help.

- Intermediate—The expression does not satisfy the required conditions, but further input might produce an acceptable result.

- Acceptable—The expression satisfies the required conditions.

Other member functions enable the setting of the values that validate() uses (e.g., range limits).

Generally, a working validator will not permit the user to enter data that causes it to return the value Invalid.

Example 14.3 is a short Work-Study Salary Calculator application that uses the two numerical validators. It takes an int and a double from the user and displays their product. Total Pay is computed and displayed when the user presses Enter.

### EXAMPLE 14.3 src/validate/numvalidate/inputform.h

```
[ ... ]
class InputForm : public QWidget {
Q_OBJECT
public:
InputForm(int ibot, int itop, double dbot, double dtop);
public slots:
void computeResult();
private:
void setupForm();
int m_BotI, m_TopI;
double m_BotD, m_TopD;
QLineEdit* m_IntEntry;
QLineEdit* m_DoubleEntry;
QLabel* m_Result;
};
[ . . . ]
```

In Example 14.4, validators are initialized with range values in the constructor and are assigned to their respective input widgets in the setupForm() function.

### EXAMPLE 14.4 src/validate/numvalidate/inputform.cpp

```
[ . . . ]
InputForm::InputForm(int ibot, int itop, double dbot, double dtop) :
m_BotI(ibot), m_TopI(itop), m_BotD(dbot), m_TopD(dtop),
m_IntEntry(new QLineEdit(0)),
m_DoubleEntry(new QLineEdit(0)),
m_Result(new QLabel(0))
{
setupForm();
move(500, 500); /*Start in mid screen (approx. */
}

void InputForm::setupForm() {
[ . . . ]
QIntValidator* iValid(new QIntValidator(m_BotI, m_TopI, this));
QDoubleValidator*
dValid(new QDoubleValidator(m_BotD, m_TopD, 2, this));
m_IntEntry->setValidator(iValid);
m_DoubleEntry->setValidator(dValid);
connect(m_IntEntry, SIGNAL(returnPressed()),
this, SLOT(computeResult()));
connect(m_DoubleEntry, SIGNAL(returnPressed()),
this, SLOT(computeResult()));
}
[ . . . ]
```

The running program looks like Figure 14.2.

### 14.2.1 Exercises: Validators

- 1. Build and run the *Work-Study Salary Calculator* application. Try to enter a non-*int* in the first LineEdit, or a non-*float* in the second.

- 2. For each of the LineEdits, find out what happens when you try to enter a value that is out of range. For example, what total pay is calculated for 2 hours of work at $3 per hour?

![](img/12fdd2321a174fc4308428425c32fe0d_470_0.png)

FIGURE 14.2 Work Study Calculator

### 14.3 Regular Expressions

**Regular expressions** are powerful tools for validating input, for extracting data from input, and for searching and replacing. A regular expression, **regexp** (or **regex** for short), describes constraints on the way a string is composed, using a formal language for pattern matching.

Regular expressions were first available in tools such as *vi*, *emacs*, *awk*, *sed*, and the POSIX Standard Library. Perl was the first mainstream programming language to integrate regular expressions so tightly into the language that it caused many people to learn regular expressions for the first time. Many enhancements have been made to the version of regular expressions that Perl recognizes. The enhancements are part of what is called Perl-style *extended* regular expressions. These extended regular expressions are also available in Java and Python. C++0x and boost also offer C++ regular expression tools.

Qt provides `QRegExp`, which implements most of the Perl-style *extended* regular expression language.

### 14.3.1 Regular Expression Syntax

Much like a string, a regular expression is a series of characters; however, not all characters are taken literally. For example, while an `‘a’` in a regular expression will match an `‘a’` in the target string, the character `‘.’` will match any character. Here `‘.’` is called a meta-character. Another common meta-character is `'*'`, which is used to indicate that zero or more of the preceding character may exist in the target string. For example, `'*a*'` would match any number of `'a'`s (including zero) in a row. There are many different kinds of meta-characters, as illustrated next.

Following are some of the most commonly used meta-characters.

### 1. Special characters

- . (the dot matches any character)

- \n (matches the newline character)

- \f (matches the form feed character)

- \t (matches the tab character)

- \xhhhh (matches the Unicode character whose code is the hexadecimal number hhhh in the range 0x0000 to 0xFFFF)

### 2. Quantifiers—Modifiers that specify the number of occurrences of the preceding character (or group) that may appear in the matching expression.

- + (1 or more occurrences)

- ? (0 or 1 occurrences)

- * (0 or more occurrences)

- {i,j} (at least i but not more than j occurrences)

### 3. Character Sets—Sets of allowable values for the character in the specified position of the matching expression. Several character sets are predefined:

- \s (matches any whitespace character)

- \S (matches any non-whitespace character)

- \d (matches any digit character: 0 to 9)

- \D (matches any non-digit character)

- \w (matches any "word" character; i.e., any letter or digit or the underscore _)

- \W (matches any non-word character)

Character sets can also be specified in square brackets:

- [AEIOU] (matches any of the characters A, E, I, O, or U)

- [a-g] (the dash makes this a range from a to g)

- [^xyz] (matches any character except for x, y, and z)
