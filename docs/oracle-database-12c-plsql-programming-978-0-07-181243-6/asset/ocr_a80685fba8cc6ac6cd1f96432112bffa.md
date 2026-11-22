Or you can disable it:

```
```sql
ALTER INDEX nk_rental_item DISABLE;
```
```

Sometimes you want to mark an index to rebuild it. You do that with the UNUSABLE keyword:

```
```sql
ALTER INDEX nk_rental_item UNUSABLE;
```
```

# Rebuild and Coalesce Indexes

You can rebuild an index, provided it isn't partitioned, with this:

```
```sql
ALTER INDEX nk_rental_item REBUILD;
```
```

If you don't have the space to rebuild an index online, you can try offline rebuilding, or coalescing the index. Coalescing is like defragmenting a disk. When you coalesce an index, it reorganizes the data and maintains fully free blocks, which eliminates the cost of releasing and reallocating blocks. Many DBAs choose to coalesce indexes because of the speed, absence of locking, and minimal incremental disk space requirements.

This syntax coalesces an index:

```
```sql
ALTER INDEX nk_rental_item COALESCE;
```
```

# Visible and Invisible Indexes

The idea of visibility or invisibility might seem odd, but the VISIBLE and INVISIBLE keywords make an index visible or invisible to the cost-based optimizer for queries. DML statements, such as INSERT, UPDATE, and DELETE statements, maintain an invisible index, but queries don't use it. As a rule, from Oracle Database 11g forward, you want the optimizer to see indexes. You can discover whether an index is invisible by checking the visibility column in the ALL_, DBA_, or USER_INDEXES view.

# TIP

Setting an index to INVISIBLE is without merit when the DBA has set the OPTIMIZER_USE_INVISIBLE_INDEXES parameter to true because it makes all invisible indexes visible.

You make an index visible with this:

```
```sql
ALTER INDEX nk_rental_item VISIBLE;
```
```

# Rename Indexes

Renaming an index is something to consider if you originally chose a poorly descriptive index name. Here's the syntax:

```
```sql
ALTER INDEX nk_rental_item RENAME TO naturalkey_rental_item;
```
```

# Use Existing Indexes

You can use the ALTER TABLE statement to let a table's primary key column use an existing index, like so:

```
```sql
ALTER TABLE rental_item ENABLE PRIMARY KEY USING nk_rental_item;
```
```

Don't forget that some views in the data catalog let you see the indexes you've already created.