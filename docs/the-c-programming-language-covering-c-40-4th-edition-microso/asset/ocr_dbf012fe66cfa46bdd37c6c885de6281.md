A block may contain declaration statements (§8.5). The scope of a local variable or constant declared in a block is the block.

Within a block, the meaning of a name used in an expression context must always be the same (§7.6.2.1).

A block is executed as follows:

+   * If the block is empty, control is transferred to the end point of the block.
+   * If the block is not empty, control is transferred to the statement list. When and if control reaches the end point of the statement list, control is transferred to the end point of the block.

The statement list of a block is reachable if the block itself is reachable.

The end point of a block is reachable if the block is empty or if the end point of the statement list is reachable.

A block that contains one or more yield statements (§8.14) is called an *iterator block*. Iterator blocks are used to implement function members as *iterators* (§10.14). Some additional restrictions apply to *iterator* blocks:

+   * It is a compile-time error for a return statement to appear in an *iterator block* (but yield return statements are permitted).
+   * It is a compile-time error for an *iterator block* to contain an unsafe context (§18.1). An iterator block always defines a safe context, even when its declaration is nested in an unsafe context.

# 8.2.1 Statement Lists

A *statement list* consists of one or more statements written in sequence. Statement lists occur in blocks (§8.2) and in switch-blocks (§8.7.2).

```
statement-list:
   statement
   statement-list  statement
```

A statement list is executed by transferring control to the first statement. When and if control reaches the end point of a statement, control is transferred to the next statement. When and if control reaches the end point of the last statement, control is transferred to the end point of the statement list.