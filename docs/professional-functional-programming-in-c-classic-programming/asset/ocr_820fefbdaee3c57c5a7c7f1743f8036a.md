# Applied Functional Modularization

# WHAT'S IN THIS CHAPTER?

+   - A functional approach to running SQL queries

Many of the chapters that describe particular techniques of functional programming have had their own illustrative examples, practical things to do with those techniques. The nature of the techniques makes it somewhat complicated to come up with examples that are useful and meaningful to most readers — it’s almost like describing the `for` statement in C# and trying to list all the things you can practically do with it. There are so many different possibilities that it seems more worthwhile to stay with basic, generic examples that apply to the widest possible family of scenarios.

Nevertheless, this chapter provides an example for the use of functional modularization techniques to achieve something practical. Hopefully it will serve as additional food for thought, to give your own creativity another push.

# EXECUTING SQL CODE FROM AN APPLICATION

The example deals with the simple scenario of executing some SQL code from an application — to generate some default data, for instance. You may find code like this in many applications:

```
```csharp
static void FillDatabase() {
    using(var conn = new SqlCeConnection(DBCONNSTR)) {
        conn.Open();
        try {
            using(var trans = conn.BeginTransaction()) {
```
```