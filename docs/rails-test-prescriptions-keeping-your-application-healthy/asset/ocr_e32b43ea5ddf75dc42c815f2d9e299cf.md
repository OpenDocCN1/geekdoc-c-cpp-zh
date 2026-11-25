Under normal circumstances, each model in your application will have an associated fixture file. The fixture file is in YAML format, a data-description format often used as an easier-to-type alternative to XML.¹ The details of YAML syntax are both way outside the scope of this book and largely irrelevant to fixtures—YAML contains a number of advanced features that don’t need to concern us here.

Each entry in a fixture file starts with an identifier for that entry, followed by the attributes for that entry. This sample contains two entries for a hypothetical User class and would go in test/fixtures/users.yml:

```
Line 1
fred:
  first_name: Fred
  last_name: Flintstone
  email: flintstone@slaterockandgravel.com

barney:
  first_name: Barney
  last_name: Rubble
  email: bubble@slaterockandgravel.com/
```

YAML syntax is somewhat reminiscent of Python, both in the colon used to separate key/value pairs (also a feature of Ruby 1.9) and in the use of indentation to mark the bounds of each entry. The fact that line 6, barney:, is outdented two spaces indicates to the YAML parser that a new entry has begun. Strings do not need to be enclosed in quotation marks, although it doesn’t hurt if you find it more readable.² A multiline string can be specified by putting a pipe character (|) on one line with the attribute name. The multiline string can then be written over the next set of lines; each line must be indented relative to the line with the attribute name. Once again, outdenting indicates the end of the string.

```
fred:
  first_name: Fred
  last_name: Flintstone
  description: |
    Fred is very tall.
    He is not very small.
```

The Rails fixture creation process uses information in your database to coerce the values to the proper type. I write dates in SQL format (yyyy-mm-dd), though any format readable by Ruby’s Date.parse() will work.

1. YAML stands for Yet Another Markup Language, which you probably figured out already.

2. Quotation marks are necessary around a string if the YAML parser would find the string ambiguous, such as if the string itself contains a colon followed by a space.