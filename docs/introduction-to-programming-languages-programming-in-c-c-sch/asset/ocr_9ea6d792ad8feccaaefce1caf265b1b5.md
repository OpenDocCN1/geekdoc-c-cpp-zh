# Chapter 5

# The Logic Programming Language, Prolog

Before we move to the logic programming paradigm, we can complete our pizza example discussed in Chapter 4 by including logic programming in this analogy. Imperative programming can be compared with making a pizza from scratch using flour, water, salt, tomato, cheese, and other topping stuff. You write the steps (recipe) and follow the steps to make the pizza. By the end of the steps, you have your pizza. Object-oriented programming uses larger components to simplify the recipe. Using the pizza analogy, it uses premade components, such as a premade pizza base and tomato sauce. Functional programming is comparable with ordering a pizza. Instead of following a recipe to make a pizza, you describe what you want your pizza to have. For example, you like to have a thin base with blue cheese, pepperoni, and bacon. Logic programming requires even less knowledge of the pizza. It allows you to describe a list of requirements, and then the system searches for solutions that satisfy your requirements. In the pizza analogy, you do not even need to know what pizza is. You can describe what you like to eat. For example, you can say that you like pasta, tomato, and mushroom. Then, the waiter or waitress can search the menu and find all the solutions that meet your requirements. Depending on how accurate and restrictive your requirements are, you may obtain many solutions, one solution, or no solution.

In this chapter, we will use Prolog as an example to study the main features and programming techniques of logic programming languages. By the end of the chapter, you should

+   - have a good understanding of the logic programming paradigm and its major differences with the imperative and functional programming paradigms;
+   - have a good understanding of variables in Prolog and their differences with variables in imperative and functional programming languages;
+   - be able to define a database that consists of multiple facts and rules;
+   - be able to write complex recursive rules;
+   - be able to write goals (questions) that inquire a database;
+   - understand the execution model of Prolog facts, rules, and goals;
+   - be able to use a Prolog programming environment, such as the GNU environment, to edit, debug, and execute Prolog programs.

# 5.1 Basic concepts of logic programming in Prolog

Logic programming describes what the problem is by a set of conditions and constraints, and leaves the computer to match the problem to the existing knowledge of facts and rules and to find solutions to the problem.