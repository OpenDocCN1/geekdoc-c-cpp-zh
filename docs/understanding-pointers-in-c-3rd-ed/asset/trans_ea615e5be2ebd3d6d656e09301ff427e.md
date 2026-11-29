

有缺陷的簇，那么FAT条目对应的簇属于某个文件，FAT条目中的值将指示文件中的下一个簇。

这意味着给定文件所属的空间由一串FAT条目映射。每个FAT条目指向链中的下一个条目。链中的第一个簇号是文件目录项中的起始簇号。当创建或扩展文件时，通过在FAT中搜索未使用的簇并将其添加到链中来为文件分配簇。反之，当删除文件时，通过清除相应的FAT条目（将其设置为0）来释放已分配给文件的簇。文件的FAT链以FAT中的条目FFFFh结束。图7.2显示了名为ICIT.PRG的文件的FAT链。

![](img/6577173eed0a4e69b21775a979fdd704_216_0.png)

## 图7.2

该文件在磁盘上占用簇号3、5、6和8。因此，文件目录项中的起始簇号为3。假设要将此文件加载到内存中，操作系统首先将起始簇号3的内容加载到内存。要找出属于此文件的下一个簇，操作系统查看FAT中的第3个条目，其中找到值5。因此，现在它将簇号5的内容加载到内存。操作系统再次查看FAT，在第5个条目中找到值6，因此将簇6的内容加载到内存。此过程持续进行，直到操作系统在FAT中找到条目FFFFh，这表明不再有属于该文件的簇。因此，进程停止。

现在我们已经了解了如何遍历FAT链，让我们深入了解一下FAT。FAT中存在的条目长度为12、16或32位，具体取决于磁盘的存储容量。尽管12位FAT可以处理4096个簇，但由于某些值被保留，只有4078个簇可用。同样，对于16位FAT，在它可以处理的可能65536个簇中，只有65518个可用。

在12位FAT中，三个字节组成两个条目。FAT中的前两个条目（0和1）保留供操作系统使用。这意味着12位FAT中的前3个字节、16位FAT中的前4个字节和32位FAT中的前8个字节不用于存储簇号。在这些3（或4、或8）个字节中，第一个字节是介质描述符字节，其余包含值FFh。这些其余字节保持未使用。介质描述符字节指定磁盘类型。对于360 KB、1.2 MB、1.44 MB和硬盘，它通常分别具有值FDh、F9h、F0h、F8h。FAT条目的内容按表7.1所示进行解释。

## 表7.1 FAT条目的含义。

| 12位 | 16位 | 32位 | 含义 |
| :--- | :--- | :--- | :--- |
| 000h | 0000h | 00000000h | 簇可用 |
| FF0h–F6h | FFF0h–FFF6h | FFFFFFF0h–FFFFFF6h | 保留簇 |
| FF7h | FFF7h | FFFFFFF7h | 如果不是链的一部分，则为坏簇 |
| FF8h–FFh | FFF8h–FFFh | FFFFFFF8h–FFFFFFFh | 文件的最后一个簇 |
| xxx | xxxx | xxxxxxxx | 文件中的下一个簇 |

如前所述，磁盘上维护着两个相同的FAT副本。每当文件被修改时，所有副本都会同时更新。如果由于读取错误导致对FAT的访问失败，操作系统会尝试另一个副本。因此，如果由于磨损或软件事故导致一个FAT副本变得不可读，另一个副本可能仍可用于救援磁盘上的文件/目录。

以下是一个程序，用于打印12位或16位FAT的两个副本的第一个扇区的内容。同样，它可以扩展以适用于32位FAT。

```c
/* Program 82 */
#include <alloc.h>
#include <dos.h>
#include <bios.h>

struct boot
{
    unsigned char jump[3] ;
    char OEMname[8] ;
    short int bps ;
    unsigned char spc ;
    short int reservedsec ;
    unsigned char fatcopies ;
    short int maxdirentries ;
    short int totalsec ;
    unsigned char mediasc ;
    short int secperfat ;
    short int secpertrack ;
    short int noofsides ;
    long int hidden ;
    long int hugesec ;
    unsigned char drivenumber ;
    unsigned char reserved ;
    unsigned char bootsignature ;
    long int volumeid ;
    char volumelabel[11] ;
    char filesystype[8] ;
    unsigned char unused[450] ;
};

struct boot bs ;
char filetypestr[8] ;

void getfat_12 ( unsigned char *pfat )
{
    int value ;
    int *fatentry ;
    int i, k ;

    for ( k = 2 ; k < 18 ; k++ )
    {
        i = k * 3 / 2 ;

        fatentry = ( int * ) ( pfat + i ) ;

        if ( ( k % 2 ) == 0 )
            value = ( *fatentry & 0x0ff ) ;
        else
            value = ( *fatentry >> 4 ) ;

        printf ( "%03x ", value ) ;
        if ( k % 9 == 0 )
            printf ( "\n" ) ;
    }
}

void read_fat_info ( long fat_num )
{
    int j, i ;

    unsigned char *p ;

    if ( strncmp ( "FAT12", filetypestr, 5 ) == 0 )
    {
        p = ( unsigned char * ) malloc ( bs.bps ) ;
        absread ( 0, 1, fat_num, p ) ;
        getfat_12( p ) ;
    }

    if ( strncmp ( "FAT16", filetypestr, 5 ) == 0 )
    {
        short int *pfat ;
        p = ( unsigned char * ) malloc ( bs.bps ) ;
        absread ( 2, 1, fat_num, p ) ;
        pfat = ( short int * ) p ;

        for ( j = 0 ; j < 2 ; j++ )
        {
            printf ( "\n%d ", j * 8 ) ;
            for ( i = 0 ; i < 8 ; i++ )
            {
                printf ( "%04x ", *pfat++ ) ;
            }
        }
    }
}

void fat_info()
{
    long int first_fat, second_fat ;

    first_fat = bs.reservedsec ;
    second_fat = bs.reservedsec + bs.secperfat ;

    printf ( "\n%s Fat Information", filetypestr ) ;
    printf ( "\n---------------------" ) ;

    printf ( "\nFirst FAT Information\n" ) ;

    read_fat_info ( first_fat ) ;

    printf ( "\n\nSecond FAT Information\n" ) ;

    read_fat_info ( second_fat ) ;
    printf ( "\n---------------------\n" ) ;
}

main()
{
    char choice ;

    clrscr() ;

    printf ( "A. Drive A" ) ;
    printf ( "\nC. Drive C" ) ;
    printf ( "\n0. Exit" ) ;

    printf ( "\nEnter the drive (A/C): " ) ;
    scanf ( "%c", &choice ) ;

    if ( absread ( choice - 65, 1, 0, &bs ) == -1 )
    {
        printf ( "Error reading sector" ) ;
        exit ( 0 ) ;
    }
    else
    {
        strcpy ( filetypestr, bs.filesystype ) ;
        filetypestr[6] = '\0' ;
    }

    fat_info() ;
}
```

每个磁盘包含两个FAT副本。在函数fat_info( )中，确定每个FAT副本的起始扇区。接下来，调用函数read_fat_info( )来读取和显示每个FAT副本的内容。由于每个副本包含多个条目，我们仅显示了12位和16位FAT的前16个条目。FAT类型的组织如图7.3所示。

### 12位FAT

| 8位 | 8位 | 8位 |
| :---: | :---: | :---: |
| E2 E3 | O3 E1 | O1 O2 |

### 16位FAT

| 8位 | 8位 | 8位 | 8位 |
| :---: | :---: | :---: | :---: |
| E3 E4 | E1 E2 | O3 O4 | O1 O2 |

### 32位FAT

| 8位 | 8位 | 8位 | 8位 | 8位 | 8位 | 8位 | 8位 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| E7 E8 | E5 E6 | E3 E4 | E1 E2 | O7 O8 | O5 O6 | O3 O4 | O1 O2 |

## 图7.3 不同FAT系统的组织。

对于32位FAT，七个半字节（半字节是一组4位）E1-E2-E3-E4-E5-E6-E7-E8组成偶数条目。请注意，这些半字节的排列是E7-E8-E5-E6-E3-E4-E1-E2，因为低字节总是先于高字节存储在内存中。这意味着如果4字节FAT条目的值为ABCD，它将存储为DCBA。奇数条目使用半字节集合O1-O2-O3-O4-O5-O6-O7-O8来表示。实际上，半字节E8和O8不参与簇号，因为32位FAT中的每个条目只有28位长。

同样，在16位FAT中，四个半字节E1-E2-E3-E4组成偶数条目，而集合O1-O2-O3-O4组成奇数条目。同样，12位FAT中的偶数和奇数条目分别由E1-E2-E3和O1-O2-O3组成。从32位FAT或16位FAT中提取奇数或偶数条目中存在的值是一项相对简单的工作。但是，要从12位FAT中提取值，我们必须使用位运算符来丢弃4个半字节组中的一个半字节。这是通过下面给出的函数getfat_12( )在我们的程序中完成的。

```c
void getfat_12 ( unsigned char *pfat )
{
    int value ;
    int *fatentry ;
    int i, k ;

    for ( k = 2 ; k < 18 ; k++ )
    {
        i = k * 3 / 2 ;

        fatentry = ( int * ) ( pfat + i ) ;

        if ( ( k % 2 ) == 0 )
            value = ( *fatentry & 0x0ff ) ;
        else
            value = ( *fatentry >> 4 ) ;
    }
}

