```
```
/*
*********************************************************************************************
*                               DATA TYPES
*********************************************************************************************
*/
typedef   unsigned char   BOOLEAN;      /* Boolean             */
typedef   unsigned char   INT8U;        /* 8 bit unsigned      */
typedef   char            INT8S;        /* 8 bit signed        */
typedef   unsigned int    INT16U;       /* 16 bit unsigned     */
typedef   int             INT16S;       /* 16 bit signed       */
typedef   unsigned long   INT32U;       /* 32 bit unsigned     */
typedef   long            INT32S;       /* 32 bit signed       */
typedef   float           FP;           /* Floating Point      */
/**PAGE**/
```
```

Using these #defines, you always know the size of each data type.

# A.8 Local Variables

Some source modules require that local variables be available. These variables are only needed for the source file (file scope) and should be hidden from the other modules. Hiding these variables is accomplished in C by using the static keyword. Variables can either be listed in alphabetical order or in functional order.

```
```
/*
*********************************************************************************************
*                               LOCAL VARIABLES
*********************************************************************************************
*/
static   char     KeyBuf[100];
static   INT16S   KeyNrd;
/**PAGE**/
```
```