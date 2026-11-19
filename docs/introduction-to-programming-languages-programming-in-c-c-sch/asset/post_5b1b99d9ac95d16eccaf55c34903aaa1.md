
\lfloor n/2 \rfloor, respectively. You cannot call any library function that can find the max-value. You can only use <, >, <=, >=, or = operators to perform comparison operations in your program.

Hint: You can use a let-form to assign the largest number from the first half to m1 and the largest number from the second half to m2, and then choose the larger one between m1 and m2.

### 35.4 Test the program using the following test cases:

```scheme
(define lst '(5))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
(define lst '(5 2 2))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
(define lst '(2 8 6 5 28 2 9))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
```

## 36. A computer system consists of hardware and software. Normally, before we physically make a piece of hardware, we simulate the hardware by a program, so that we can verify its correctness and evaluate its performance. As we know, all complex hardware components can be implemented by the basic gates AND, OR, NOT, and XOR shown in Figure 4.9.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_309_0.png)

Figure 4.9. Basic gates.

### 36.1 Write four Scheme procedures to simulate these four gates.

### 36.2 Define a Scheme procedure (fulladder x a b) to simulate the logic in Figure 4.10. The procedure must return a list with two elements '(s c), where s is the sum of a, b, and x, and c is the carry-out. Hint: You can use two procedures to produce the two results, respectively, and then write a main procedure to call the two sub procedures.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_309_1.png)

Figure 4.10. The logic of a full adder.

### 36.3 Verify your procedure by exhaustive testing. Use all valid inputs to test the procedure. There are eight valid inputs:

```
(Fulladder 0 0 0)
(Fulladder 0 0 1)
(Fulladder 0 1 0)
(Fulladder 0 1 1)
(Fulladder 1 0 0)
(Fulladder 1 0 1)
(Fulladder 1 1 0)
(Fulladder 1 1 1)
```

### 36.4 Figure 4.11 shows the design of an n-bit adder (n=32 in the figure) adder using n one-bit adders. The carry-out of bit-i is the carry-in of bit i+1, where carry-in of bit 0 is 0. Write a recursive procedure to implement the n-bit adder, and design a test plan to test the program.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_310_0.png)

Figure 4.11. Design of a n-bit adder, where n=32.

## Chapter 5

## The Logic Programming Language, Prolog

Before we move to the logic programming paradigm, we can complete our pizza example discussed in Chapter 4 by including logic programming in this analogy. Imperative programming can be compared with making a pizza from scratch using flour, water, salt, tomato, cheese, and other topping stuff. You write the steps (recipe) and follow the steps to make the pizza. By the end of the steps, you have your pizza. Object-oriented programming uses larger components to simplify the recipe. Using the pizza analogy, it uses premade components, such as a premade pizza base and tomato sauce. Functional programming is comparable with ordering a pizza. Instead of following a recipe to make a pizza, you describe what you want your pizza to have. For example, you like to have a thin base with blue cheese, pepperoni, and bacon. Logic programming requires even less knowledge of the pizza. It allows you to describe a list of requirements, and then the system searches for solutions that satisfy your requirements. In the pizza analogy, you do not even need to know what pizza is. You can describe what you like to eat. For example, you can say that you like pasta, tomato, and mushroom. Then, the waiter or waitress can search the menu and find all the solutions that meet your requirements. Depending on how accurate and restrictive your requirements are, you may obtain many solutions, one solution, or no solution.

In this chapter, we will use Prolog as an example to study the main features and programming techniques of logic programming languages. By the end of the chapter, you should

- have a good understanding of the logic programming paradigm and its major differences with the imperative and functional programming paradigms;
- have a good understanding of variables in Prolog and their differences with variables in imperative and functional programming languages;
- be able to define a database that consists of multiple facts and rules;
- be able to write complex recursive rules;
- be able to write goals (questions) that inquire a database;
- understand the execution model of Prolog facts, rules, and goals;
- be able to use a Prolog programming environment, such as the GNU environment, to edit, debug, and execute Prolog programs.

### 5.1 Basic concepts of logic programming in Prolog

Logic programming describes what the problem is by a set of conditions and constraints, and leaves the computer to match the problem to the existing knowledge of facts and rules and to find solutions to the problem.

#### 5.1.1 Prolog basics

Prolog uses a simplified version of predicate logic, which was developed to convey logic-based ideas in a written form. It is similar to natural language and thus easy to understand. To convert a natural language sentence into a predicate logic statement, you first eliminate all unnecessary words from your sentences, and then transform the sentence into the prefix notation by placing the relationship first and listing the objects in a pair of parentheses. For example,

- A computer is powerful. → powerful(computer).
- Charlie owns a computer. → own(charlie, computer).
- If a cell phone can perform computing, it must have a processor. → if computing(cellphone), contains(cellphone, processor).

A Prolog program consists of a list of facts, rules, and goals. The facts define the known relationships among objects, also called axioms. The rules define functions that generate new relationships based on existing relationships. The collection of all the facts is called the factbase. The collection of all the rules is called the rulebase. The collection of all the facts and rules is called the database. The goals are formulations of problems to be solved by searching and matching the database. The example below shows a Prolog program consisting of three types of statements:

```
% Facts about objects and their relationships
man(conrad).
man(obed).
woman(elaine).
mother_of(jane, elaine).
mother_of(jane, mike).
father_of(mike, andrew).
father_of(andrew, conrad).
```

```
% Rules that extend facts about objects and their relationships
parent_of(X, Y) :- mother(X, Y); father(X, Y).    % where ";" = "or"
grandmother_of(X, Z) :- mother_of(X, Y), parent_of(Y, Z). % "," = "and"
grandfather_of(X, Z) :- father_of(X, Y), parent_of(Y, Z).
```

Once we have written the facts and rules, we can write goals (questions) about objects and their relationships. Below is a list of goals that query the database:

```
?- grandfather_of(mike, conrad).    % Is mike grandfather of conrad
?- mother_of(X, mike).    % who is mother of mike?
?- father_of(andrew, Y).    % andrew is the father of whom?
```

The syntax of a part of the facts and rules can be defined in BNF notation as follows. BNF notation was discussed in Chapter 1.

```
<digit> ::= 0|1|2|3|4|5|6|7|8|9
<integer> ::= <digit>|<number><digit>
<float> ::= <integer>.<integer>
<number> ::= <integer>|<float>
<lowercase> ::= a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z
<uppercase> ::= A|B|C|D|E|F|G|H|I|J|K|L|M|N|O|P|Q|R|S|T|U|V|W|X|Y|Z
<underscore> ::= _
<control> ::= !|repeat|fail
<char> ::= <lowercase>|<uppercase>|<digit>
<identifier> := <lowercase><identifier><char>
<literal> ::= <number>|<identifier>
<literals> ::= <literal>|<literal>, <literal>
<object> ::= <literal>|<identifier>|<variable>
<objects> ::= <object>|<object>, <object>
<variable> ::= <uppercase>|<underscore>|<variable><char>
<predicate> ::= <identifier>
<assignment> ::= <variable>is<expression>
<clause> ::= <control>|<assignment>|<predicate>|<objects>
<clauses> ::= <clause>|<clause>, <clause>|<clause>|<clause>; <clause>
<fact> ::= <predicate>(<literals>).
<rule> ::= <clause>, |<clause>:-. | <clause> :- <clauses>.
<statement> ::= <fact>|<rule>
<statements> ::= <statement>|<statement><statement>
<goal> ::= <clauses>.
```

A number of terminologies and concepts are exposed through the example and the simplified definition above. A Prolog database consists of a list of statements. A statement is a fact or a rule, which consists of clauses. The clauses are in prefix notation, starting with the predicate, also called relationship, followed by a list of objects or literals in a pair of parentheses, which are called arguments of the clauses. The set of facts or rules with the same predicate and the same arity (the number of arguments) can be represented in a notation of predicate/arity. For example, man/1, woman/1, mother_of/2, parent_of/2, and grandfather_of/2.

A name starting with an uppercase letter or the underscore is a variable. Numbers and identifiers are literals. Notice that identifiers start with a lowercase character. It cannot start with a number or other characters. It cannot contain special characters. For example, 31st_december and mac&cheese are not valid identifiers or literals. The arguments of a fact are all literals, while the arguments of a rule are normally variables, but can have some literals.

Unlike the variables and names in imperative and functional programming languages, a Prolog variable is a placeholder, not a memory location or a named value. A variable that begins with an uppercase letter is a named variable, while a variable that begins with the underscore character is an anonymous variable or unnamed variable. Both input value and return value can be passed to a named variable when calling a function (a clause). The anonymous variables are pure placeholders. Neither an input value nor a return value can be passed to an anonymous variable. We use an anonymous variable in a rule or in a goal if we do not need or do not care about the value of the variable.

A rule states a general relationship and normally uses variables as arguments. Rules are used to conclude a specific fact or another rule based on given conditions. A rule consists of three parts. The first part is called the conclusion. The second part is a two-character symbol " :- ", with the meaning of "if". The third part is called the conditions. A rule states that if the conditions are true, the conclusion is true.

A goal is a question that queries the database. The syntax of a goal is the same as a clause or clauses that are executed in the query mode. To simplify the query, a complex goal with multiple clauses can be defined as a rule in the database. When executing the query, the conclusion part of the rule can be entered as the goal.

Next, we will study the structures and programming models of Prolog facts, rules, and goals in detail.
