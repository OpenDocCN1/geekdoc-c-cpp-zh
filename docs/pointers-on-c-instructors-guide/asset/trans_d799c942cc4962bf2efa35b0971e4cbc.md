

## 解决方案 15.11c

```c
int process_request( void );

/**
 * Size of the longest request we will accept. This is large enough for
 * the request type, a 20 character description, and a few long integers.
 */
#define MAX_REQUEST_LINE_LENGTH 100
```

```c
/**
 * Transaction decoding and processing for the inventory system.
 */
#include <stdio.h>
#include "part.h"
#include "io.h"
#include "process.h"

/**
 * These functions implement the various transactions. They are static
 * because they are called only by the transaction decoding function that
 * appears later in this module.
 */

/**
 * total
 */
static void
total( void )
{
    Part_number p;
    Part part;
    Value total_value;

    /**
     * Read each part and add its value to the total.
     */
    total_value = 0;
    for( p = last_part_number(); p > 0; p -= 1 )
        if( read_part( p, &part ) )
            total_value += part.total_value;

    printf( "Total value of inventory = %.2f\n", total_value );
}

/**
 * new_part
 */
static void
new_part( char const *description, Quantity quantity, Value price_each )
{
    Part part;
    Part_number part_number;

    /* Copy the arguments into the Part structure. */
    strcpy( part.description, description );
    part.quantity = quantity;
    part.total_value = quantity * price_each;

    /* Get the smallest part number that is not currently being used and
       write the information for this part. */
    part_number = next_part_number();
    write_part( part_number, &part );
    printf( "%s is part number %lu\n", description, part_number );
}

/*
   buy and sell
*/
static void
buy_sell( char request_type, Part_number part_number, Quantity quantity,
          Value price_each )
{
   Part part;

   if( !read_part( part_number, &part ) )
      fprintf( stderr, "No such part\n" );
   else {
      if( request_type == 'b' ) {
         /* Buy. */
         part.quantity += quantity;
         part.total_value += quantity * price_each;
      }
      else {
         /* Sell: make sure we've got enough to sell. If so,
            compute the profit on this sale. */
         Value unit_value;

         if( quantity > part.quantity ) {
            printf( "Sorry, only %hu in stock\n",
                    part.quantity );
            return;
         }

         unit_value = part.total_value / part.quantity;
         part.total_value -= quantity * unit_value;
         part.quantity -= quantity;
         printf( "Total profit: $%.2f\n",
                 quantity * ( price_each - unit_value ) );

         write_part( part_number, &part );
      }
   }
}

/**
 * "delete"
 */
static void
delete( Part_number part_number )
{
    Part part;

    if( !read_part( part_number, &part ) )
        fprintf( stderr, "No such part\n" );
    else {
        part.description[ 0 ] = '\0';
        write_part( part_number, &part );
    }
}

/**
 * "print"
 */
static void
print( Part_number part_number )
{
    Part part;

    if( !read_part( part_number, &part ) )
        fprintf( stderr, "No such part\n" );
    else {
        printf( "Part number: %lu\n", part_number );
        printf( "Description: %s\n", part.description );
        printf( "Quantity on hand: %hu\n", part.quantity );
        printf( "Total value: %.2f\n", part.total_value );
    }
}

/**
 * "print all"
 */
static void
print_all( void )
{
    Part_number p;
    Part part;

    printf( "Part number   Description           Quantity   Total value\n" );
    printf( "======== ============ ========== ===============\n" );
    for( p = 1; p <= last_part_number(); p += 1 )
        if ( read_part( p, &part ) )
            printf( "%11lu %-*.*s %10hu %11.2f\n",
                    p, MAX_DESCRIPTION, MAX_DESCRIPTION,
                    part.description, part.quantity,
                    part.total_value );
}

/*
** Decode and process one transaction.
*/
int process_request( void )
{
    char request[ MAX_REQUEST_LINE_LENGTH ];
    char request_type[ 10 ];
    char description[ DESCRIPTION_FIELD_LEN ];
    Part_number part_number;
    Quantity quantity;
    Value price_each;
    char left_over[ 2 ];

    /*
    ** Prompt for and read the request. If end of file is reached, return
    ** FALSE to stop the main transaction loop.
    */
    fputs( "\nNext request? ", stdout );
    if ( fgets( request, MAX_REQUEST_LINE_LENGTH, stdin ) == NULL )
        return FALSE;

    /*
    ** See what type of request it is and decode the arguments. Note the
    ** attempt to extract one extra string (left_over) from each request to
    ** ensure that the user doesn't enter too much data.
    */

    /*
    ** "end" and "total": take no arguments
    */
    if ( sscanf( request, "%10s %1s", request_type, left_over ) == 1 &&
         ( strcmp( request_type, "end" ) == 0
           || strcmp( request_type, "total" ) == 0 ) ) {
        if ( request_type[ 0 ] == 'e' )
            /*
            ** 'end' request: return FALSE to stop the main
            ** transaction loop.
            */
            return FALSE;
        else
            total();
    }
    /*
    ** "new": requires description, quantity, cost each.  It uses the next
    ** available part number.
    */
    else if ( sscanf( request, "new %20[^,],%lu,%lf %s",
                 description, &quantity, &price_each, left_over ) == 3 ) {
        new_part( description, quantity, price_each );
    }
    /*
    ** "buy" and "sell": require part-number, quantity, price each.
    */
    else if ( sscanf( request, "%10s %lu,%hu,%lf %s", request_type,
                 &part_number, &quantity, &price_each, left_over ) == 4 &&
          ( strcmp( request_type, "buy" ) == 0
           || strcmp( request_type, "sell" ) == 0 ) ) {
        buy_sell( request_type[ 0 ], part_number, quantity,
                price_each );
    }
    /*
    ** "delete" and "print": require a part number.
    */
    else if ( sscanf( request, "%10s %lu %s", request_type, &part_number,
                 left_over ) == 2 &&
          ( strcmp( request_type, "delete" ) == 0
           || strcmp( request_type, "print" ) == 0 ) ) {
        if ( request_type[ 0 ] == 'd' )
            delete( part_number );
        else
            print( part_number );
    }
    /*
    ** "print all": takes no arguments.
    */
    else if ( sscanf( request, "print %10s %s", request_type, left_over ) == 1
         && strcmp( request_type, "all" ) == 0 ) {
        print_all();
    }
    /*
    ** If nothing else worked, it must be an error.  Print an error message
    ** if the input line was not empty.
    */
    else {
        if ( sscanf( request, "%10s", request_type ) == 1 )
            fprintf( stderr, "Invalid request: %s\n", request_type );
    }

    /*
    ** Return TRUE so that the main transaction loop keeps going.
    */
    return TRUE;
}
```

## 解决方案 15.11d

将所有 I/O 函数定义在同一个模块中，既简化了从程序其他部分访问库存文件，也增强了未来的可维护性。该模块使用零件号来确定文件中零件存储的位置；在读取或写入之前，fseek 用于将文件定位到适当位置。由于不存在零件号零，文件中的该位置用于存储关于库存文件本身的信息，具体来说，当前正在使用的最大零件号和文件中最早被删除的零件号。原则上，这些值不需要在文件关闭之前才写入文件。该程序在它们变化时就将其写入，以便在程序中断或异常终止时不会丢失任何信息。

请注意，文件以二进制模式打开，因为我们正在写入二进制数据。在某些系统上，忘记这一点会导致执行行尾处理，从而损坏文件。例如，数量十二与换行符无法区分；如果它实际上被写成回车/换行符对，则生成的记录将比应有的长度更长，并会覆盖下一个零件的开头。

```c
/*
** Declarations and prototypes for I/O functions.
*/
/*
** Open the inventory file. Takes the filename as the only argument and
** returns a boolean: TRUE if successful, else FALSE.
*/
int open_file( char const *filename );
/*
** Close the inventory file.
*/
void close_file( void );
/*
** Return the number of the last part on file.
*/
Part_number last_part_number( void );
/*
** Return the next available part number.
*/
Part_number next_part_number( void );
```

