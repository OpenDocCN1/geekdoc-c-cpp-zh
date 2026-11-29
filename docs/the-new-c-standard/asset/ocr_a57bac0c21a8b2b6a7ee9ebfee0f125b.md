If there are sequences of preprocessing tokens within the list of arguments that would otherwise act as preprocessing directives [47], the behavior is undefined.

# # Commentary

In the following code fragment:

```
#define FUNC_MACRO(x) /* ... */
FUNC_MACRO(
#define M 44
#if VAL == 1
    3
#else
    4
#endif
)
```

possible behaviors include:

+   - Treating the sequence of preprocessing tokens between the matches parentheses treated as its argument.
+   - Treating those sequences of preprocessing tokens that have the form of a preprocessing directive as such a directive, i.e., defining M an object-like macro and passing either 3 or 4 as the argument to FUNC_MACRO.
+   - Issuing a diagnostic and failing to translate the source file.

Preprocessing directives can occur within the list of arguments in automatically generated, or processed, code. For instance, an expression original written by a developer may be expanded or split over several lines (source is often emailed and some email programs have a lower limit on the number of characters on a line than the C Standard).

Suppose line number 123 of a source file contained

```
dgay(some_very_long_and_complicated_expression_that_I + will_not_provide_in_full_detail, but_you_can_well_im
```

a tool that converted C source into a form suitable for emailing might convert this to one of several forms:

+   - Splitting long lines is the simplest approach:

```
#line 123
dgay(some_very_long_and_complicated_expression_that_I
+ will_not_provide_in_full_detail,
but_you_can_well_imagine_that_such_messy_things_ +
can_easily_arise + in_scientific_computation);
```

Using line splicing would not help because the method of counting line numbers is not altered by the presence of line splices.

+   - Splitting long lines and adding #line directives so that any diagnostic messages can be related back to the original source might be more developer friendly:

```
#line 123
dgay(some_very_long_and_complicated_expression_that_I
#line 123
will_not_provide_in_full_detail,
#line 123
but_you_can_well_imagine_that_such_messy_things_ +
#line 123
can_easily_arise + in_scientific_computation);
```