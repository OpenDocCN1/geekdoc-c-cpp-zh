```
queue *n -> item : front = rear = NULL ;
front ( )
void
{
while( q -> link -> link != NULL )
q = q -> link ;
item = q -> link -> item
free( q -> link ) ;
front = q ;
q -> link = NULL
}
return item ;
}
```

# Output

Deleted item : 10
Deleted item : 20

# Exercises

[A] Answer the following questions:

(a) Given the statement,
maruti.engine.bolts = 25 ;
which of the following is True?

+   1. Structure bolts is nested within structure engine
+   2. Structure engine is nested within structure maruti
+   3. Structure maruti is nested within structure engine
+   4. Structure maruti is nested within structure bolts

```
(b) struct time
{
int hours ; int minutes ; int seconds ;
}t;
struct time *pt ;
pt = &t ;
```