```
return i;
return -1;
}
int getPriority( char op ) {
/*
*returns priority of op.
*/
return priorities[ getIndex(op) ];
}

char getAssociativity( char op ) { /*
*returns associativity of op. */
return associates[ getIndex(op) ]; }
void processOp( char op, queue *q, stack *s ) {
/*
*performs processing of op.
*/
switch(op) {
case ')':
printf( "\tS pushing )...\n" );
sPush( s, op );
break;
case '(':
while( !qEmpty(q) ) {
```