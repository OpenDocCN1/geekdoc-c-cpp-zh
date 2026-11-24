This message may be surrounded by site and version specific details and may be followed by the Miranda system prompt, Miranda.

Exit from Miranda systems is achieved by typing /quit or /q, to which Miranda responds: Miranda logout and then returns control to the UNIX shell.

# Using the Miranda system

The Miranda interactive system issues a prompt and waits for the programmer to type something. The programmer may type either an expression to be evaluated or an instruction to the Miranda system; all instructions start with a slash (for example, /q to quit from Miranda, or /e to ask Miranda to edit a file). Miranda will either evaluate the expression or obey the instruction; it then issues a fresh prompt and waits for the programmer to type something else.

The simplest use of Miranda is to type in an expression to be evaluated; in this way, Miranda acts rather like a desk calculator.

All Miranda expressions and instructions, when entered at the prompt, must be terminated by a newline. The following is an example of an expression with the Miranda system response:

```
Miranda 3 + 4
7
```

Miranda responds to the expression by simply displaying the result: 7.

An expression cannot be split across more than one line; if it seems incomplete then the system will give an error message, such as:

```
Miranda 3 +
syntax error - unexpected newline
```

# Standard operators

Miranda provides built-in functions for the standard arithmetical and relational operations. The rest of this section discusses their general characteristics, more specific detail being provided in subsequent sections.

Examples:

```
Miranda 34 + 56
90
```

```
Miranda 2.0 * 3.5
7.0
```