Don't forget to bring in your function the $wpdb object from the global scope.

# dbDelta() Tips for Success

Function dbDelta() can be tricky to use. MySQL's tolerance for syntax errors or approximations is limited, and so is dbDelta(), which is basically a wrapper function. It takes a single space (missing or extra) to fail the function call and sometimes to fail silently.

# Watching Your SQL Syntax and Style

dbDelta() is touchy and needs the SQL statement to be formatted with care:

+   - Put each field on its own line in your SQL statement.
+   - Use the key word KEY rather than its synonym INDEX.
+   - Don't use extra spaces between MySQL keywords.

The simplest way to make sure your SQL statement is cleanly formatted is to design your table in a tool such as phpMyAdmin (see Chapter 18, “The Developer Toolbox”) and then export your table structure, as shown in Figure 7-8. The SQL generated will generally be formatted and indented in a suitable way for dbDelta().

![](bbox=[0.092, 0.54, 0.72, 0.815])

FIGURE 7-8