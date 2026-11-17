This example (repeated from above) shows a nested block which serves both purposes: it includes two statements (plus a declaration) in the body of a while statement, and it provides the scope for the declaration of q.

```
void
free_intlist (struct intlistlink *p)
{
  while (p)
  {
    struct intlistlink *q = p;
    p = p->next;
    free (q);
  }
}
```

# 19.5 return Statement

The return statement makes the containing function return immediately. It has two forms. This one specifies no value to return:

```
return;
```

That form is meant for functions whose return type is void (see Section 11.4 [The Void Type], page 50). You can also use it in a function that returns nonvoid data, but that’s a bad idea, since it makes the function return garbage.

The form that specifies a value looks like this:

```
return value;
```

which computes the expression value and makes the function return that. If necessary, the value undergoes type conversion to the function’s declared return value type, which works like assigning the value to a variable of that type.

# 19.6 Loop Statements

You can use a loop statement when you need to execute a series of statements repeatedly, making an iteration. C provides several different kinds of loop statements, described in the following subsections.

Every kind of loop statement is a complex statement because contains a component, here called body, which is a nested statement. Most often the body is a block.

# 19.6.1 while Statement

The while statement is the simplest loop construct. It looks like this:

```
while (test)
  body
```

Here, body is a statement (often a nested block) to repeat, and test is the test expression that controls whether to repeat it again. Each iteration of the loop starts by computing test and, if it is true (nonzero), that means the loop should execute body again and then start over.