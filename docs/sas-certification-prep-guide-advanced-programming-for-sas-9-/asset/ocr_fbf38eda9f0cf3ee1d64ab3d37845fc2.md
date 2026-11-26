![](bbox=[0.226, 0.081, 0.696, 0.335])

Once SAS code is in the input stack, SAS

+   - reads the text in the input stack (left-to-right, top-to-bottom)
+   - routes text to the appropriate compiler upon demand
+   - suspends this activity when a step boundary such as a RUN statement is reached
+   - executes the compiled code if there are no compilation errors
+   - repeats this process for any subsequent steps.

![](bbox=[0.226, 0.513, 0.396, 0.686])

# Tokenization

Between the input stack and the compiler, SAS programs are tokenized into smaller pieces. A component of SAS known as the word scanner divides program text into fundamental units called tokens.

+   - Tokens are passed on demand to the compiler.
+   - The compiler requests tokens until it receives a semicolon.
+   - The compiler performs a syntax check on the statement.