# # Raw String Literals

+   - interpretation of escape sequences (e.g., “\n”) inside string literal can be avoided by using raw literal
+   - raw literal has form:
+     - `prefix R"delimiter(raw_characters)delimiter"`
+   - optional prefix is string-literal prefix (e.g., u8)
+   - optional delimiter is sequence of characters used to assist in delimiting string
+   - raw_characters is sequence of characters comprising string
+   - escape sequences not processed inside raw literal
+   - raw literal can also contain newline characters
+   - examples of raw string literals:
+     - `R"(He said, "No.")"`
+     - `u8R"(He said, "No.")"`
+     - `R"foo(The answer is 42.)foo"`
+     - `R"(|+-) ?[:digit:]|+)"`