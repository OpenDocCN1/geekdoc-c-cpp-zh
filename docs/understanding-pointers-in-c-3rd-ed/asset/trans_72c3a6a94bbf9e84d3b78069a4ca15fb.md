

```c
strcpy ( ( *sr ) -> data, f ) ;
p = ( char * ) malloc ( ( strlen ( l ) + 1 ) ) ;
if ( p == NULL )
{
    printf ( "\nout of memory" ) ;
    exit ( 1 ) ;
}
strcpy ( p, l ) ;
( *sr ) -> loc = p ;
}
else
{
    flag = strcmp ( ( *sr ) -> data, f ) ;
    if ( flag == 0 )
    {
        printf ( "org : %s", ( *sr ) -> loc ) ;
        if ( strlen ( ( *sr ) -> loc ) > 4 )
            printf ( "\n" ) ;
        printf ( "%s\n", ( *sr ) -> data ) ;
        printf ( "dup : %s", l ) ;
        if ( strlen ( l ) > 4 )
            printf ( "\n" ) ;
        printf ( "%s\n\n", f ) ;
    }
    else if ( flag < 0 )
        insert ( &( ( *sr ) -> leftchild ), l, f ) ;
    else
        insert ( &( ( *sr ) -> rightchild ), l, f ) ;
}
return ;
}
```

为定位重复名称，我们创建了一棵二叉树。在访问磁盘上的每个目录时，其中的文件会逐一插入到二叉树中。在此插入过程中，如果发现文件名已存在于树中，则会同时显示其原始路径和新路径。

btreenode 结构用于表示二叉树中的一个节点。节点的 data 字段用于存储文件名，字符指针（char *loc）用于存储文件的路径名或位置。

在查找文件名时，我们需要频繁在目录之间切换。程序执行结束后，应将当前目录正确恢复到程序开始时的值。因此，在调用任何函数之前，我们通过调用 getcwd()（获取当前工作目录）将当前目录存储在缓冲区中。该缓冲区在 main() 结束前用于通过调用 chdir()（更改目录）来恢复当前目录。

程序的核心是递归函数 disktree()。它递归遍历磁盘上存在的所有目录。该函数首先获取当前目录并将其存储在缓冲区中。此缓冲区稍后将用于将值传递给 insert() 函数，以及在遍历完所有子目录后切换回父目录。

标准库函数 findfirst() 和 findnext() 已被用于搜索文件。如果目录项的属性为 FA_DIREC 且大小为零，则表示它是一个目录。程序使用 chdir() 切换到该目录并再次调用 disktree()。当控制再次返回到此点时，会调用 chdir() 将目录更改为父目录。另一方面，如果找到一个文件，则使用 insert() 函数将其插入二叉树中。insert() 函数在二叉搜索树中插入一个新节点。传递给它的第一个参数是指向指针的指针。我们最初传递唯一的全局指针 bt，它保存整个树。请注意，bt 在程序开始时初始化为 NULL。第二个参数是指向包含文件名位置的字符串的指针，而第三个参数是指向文件名本身的指针。

语句 if ( *sr == NULL ) 用于测试树是否为空。如果树为空，则使用 malloc( ) 为节点分配内存。leftchild 和 rightchild 设置为 NULL。文件名通过 strcpy( ) 复制到节点的 data 部分。文件名的位置不能简单地复制到节点中，因为 btreenode 的数据成员 loc 不是数组而是指针。因此，首先使用字符指针分配与字符串长度等价的内存，然后将字符串复制到 loc 指针内部。

如果树非空，则使用 strcmp( ) 将 f 中包含的文件名与第一个节点的 data 进行比较。如果 strcmp( ) 的返回值为零，则表示文件名已存在，因此我们打印已存在节点的 data（即文件名和位置），并将其报告为原始文件。我们还打印当前文件名 f 和位置 loc，并将其报告为重复项。由于这些是重复项，它们不会被插入树中。如果 strcmp( ) 的返回值小于零，我们调用 insert( ) 函数，第一个参数为 ( *sr ) -> leftchild，以将此新文件作为当前节点的子节点添加。另一方面，如果 strcmp( ) 的返回值大于零，则新文件作为当前节点的右子节点添加。

因此，使用二叉搜索树，我们能够在构建树的同时快速定位重复名称的文件。

## 哈希

假设你想编写一个应用程序，生成 1 到 32,767 范围内的 1000 个随机数。所有随机数都必须是唯一的。例如，一旦生成数字 511，就不能再生成它。你提议使用一个不生成唯一数字的随机数生成函数 rand( )，并设计一种方案来拒绝之前生成的随机数。因此，你需要记住生成的随机数。为此目的使用一个 32,767 元素的布尔数组是浪费的。如果使用链表，判断数字是否已生成所需的时间会随着链表增长而增加。在这种情况下，可以使用哈希技术。在这里，我们将哈希表分为 32 个桶。每个桶将保存特定范围内的数字。例如，0 到 1000 范围内的随机数将存储在桶 0 中，1001 到 2000 范围内的数字将存储在桶 1 中，以此类推。我们将这些数字存储在附加到每个桶的链表中。此安排在下图 7.5 中所示。

![](img/6577173eed0a4e69b21775a979fdd704_240_0.png)

图 7.5

在搜索数字时，我们首先会到达适当的桶，然后在与其关联的链表中搜索该数字。下面是一个实现此哈希技术的程序。

```c
/* Program 89 */
/* program to generate unique random no's using hashing */
#include "alloc.h"
#include "stdio.h"

struct node
{
    int data ;
    struct node *link ;
} ;

struct node *bucks[33] ;

void addtolist ( int, int ) ;
void printlist ( void ) ;
int search_list ( int, int ) ;

main( )
{
    int num, sflag ;
    char ch ;

    clrscr( ) ;
    randomize( ) ;

    while ( 1 )
    {
        printlist( ) ;

        printf ( "\nDo you want to generate a random num ? (Y/N): " ) ;
        ch = tolower ( getch( ) ) ;

        if ( ch != 'y' )
            break ;

        num = random ( 32767 ) ;
        printf ( "\nRandom no. is %d", num ) ;

        sflag = search_list ( num / 1000, num ) ;

        if ( sflag )
            printf ( "\n%d is present in the List", num ) ;
        else
        {
            printf ( "\n%d not present", num ) ;
            printf ( "\nAdd it in the List (y/n): " ) ;
            ch = getche( ) ;

            if ( tolower ( ch ) == 'y' )
                addtolist ( num / 1000, num ) ;
        }
    }
}

void addtolist ( int index, int data )
{
    struct node *q, *r, *temp ;

    temp = q = bucks[ index ] ;

    r = malloc ( sizeof ( struct node ) ) ;
    r -> data = data ;

    /* if list is empty */
    if ( q == NULL || q -> data > data )
    {
        q = r ;
        q -> link = temp ;
        bucks[ index ] = q ;
    }
    else
    {
    /* traverse the list */
    while ( temp != NULL )
    {
        if ( ( temp -> data < data ) && ( temp -> link -> data > data )
        || ( temp -> link == NULL ) )
        {
            r -> link = temp -> link ;
            temp -> link = r ;
            return ;
        }
        temp = temp -> link ;
    }
    r -> link = NULL ;
    temp -> link = r ;
    }
}

int search_list ( int index, int data )
{
struct node *p ;
p = bucks[ index ] ;
if ( p == NULL )
return 0 ;
else
{
while ( p != NULL )
{
if ( p -> data == data )
return 1 ;
else
p = p -> link ;
}
return 0 ;
}
}

void printlist ( void )
{
struct node *p ;
int i ;
printf( "\nlist : " ) ;
for ( i = 0 ; i < 33 ; i++ )
{
p = bucks[i] ;
while ( p != NULL )
{
printf( "%d ", p -> data ) ;
p = p -> link ;
}
}
}
```

我们已使用标准库函数 random( ) 生成随机数。语句 struct node* bucks[33] 定义了一个指针数组。数组中的每个指针都指向与该桶关联的链表。因此，bucks[0] 将指向保存 0 到 1000 范围内数字的链表，bucks[1] 将指向保存 1001 到 2000 范围内数字的链表，以此类推。该数组声明为全局，因此最初所有元素都指向 NULL。

在存储随机数时，我们首先会到达适当的哈希桶，然后在与该桶关联的链表中搜索该数字。

