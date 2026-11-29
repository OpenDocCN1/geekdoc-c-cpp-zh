
defective cluster, then the cluster corresponding to the FAT entry is part of a file, and the value in the FAT entry would indicate the next cluster in the file.

This means that the space that belongs to a given file is mapped by a chain of FAT entries. Each FAT entry points to the next entry in the chain. The first cluster number in the chain is the starting cluster number in the file's directory entry. When a file is created or extended, a cluster is allocated to the file by searching the FAT for unused clusters and adding them to the chain. Vice versa, when a file is deleted, the cluster that has been allocated to the file is freed by clearing corresponding FAT entries (by setting them to 0). The FAT chain for a file ends with an entry FFFFh in the FAT. Figure 7.2 shows a FAT chain for a file called ICIT.PRG.

![](img/6577173eed0a4e69b21775a979fdd704_216_0.png)

## Figure 7.2

This file occupies cluster number 3, 5, 6 and 8 on the disk. Hence the starting cluster number in the directory entry for the file is 3. Suppose this file is to be loaded into memory then OS would first load starting cluster number—3's contents into memory. To find out the next cluster belonging to this file OS looks at entry number 3 in FAT where it finds a value 5. Therefore, now it loads the contents of cluster number 5 into memory. Once again OS looks at the FAT and finds in entry number 5 a value 6, hence it loads the contents of cluster 6 into memory. This process goes on till the OS finds an entry FFFFh in FAT, which indicates that there are no more clusters belonging to the file. Hence the process stops.

Now that we have understood how the FAT chain is traversed, let's dig a little deeper into the FAT. The entries present in FAT are 12, 16 or 32 bits long depending on the storage capacity of the disk. Though a 12-bit FAT can handle 4096 clusters only 4078 clusters are available for use since some values are reserved. Similarly, for a 16-bit FAT out of the possible 65536 clusters that it can handle only 65518 are available for use.

In a 12-bit FAT three bytes form two entries. The first two entries (0 and 1) in the FAT are reserved for use by the OS. This means that first 3 bytes in a 12-bit FAT, first 4 bytes in 16-bit FAT and first 8 bytes in a 32-bit FAT are not used for storing cluster numbers. Out of these 3 (or 4, or 8) bytes, the first byte is the media descriptor byte and the balance contains the value FFh. These balance bytes remain unused. The media descriptor byte specifies the type of the disk. It typically has a value FDh, F9h, F0h, F8h for a 360 KB, 1.2 MB, 1.44 MB and a hard disk respectively. The contents of a FAT entry are interpreted as shown in Table 7.1.

## Table 7.1 Meaning of FAT entries.

| 12-bit | 16-bit | 32-bit | Meaning |
| :--- | :--- | :--- | :--- |
| 000h | 0000h | 00000000h | Cluster available |
| FF0h–F6h | FFF0h–FFF6h | FFFFFFF0h–FFFFFF6h | Reserved cluster |
| FF7h | FFF7h | FFFFFFF7h | Bad cluster if not part of chain |
| FF8h–FFh | FFF8h–FFFh | FFFFFFF8h–FFFFFFFh | Last cluster of file |
| xxx | xxxx | xxxxxxxx | Next cluster in file |

As we saw earlier, two identical copies of FAT are maintained on the disk. All copies are updated simultaneously whenever files are modified. If access to a FAT fails due to a read error, the OS tries the other copy. Thus, if one copy of the FAT becomes unreadable due to wear or a software accident, the other copy may still make it possible to salvage the files/directories on the disk.

Here is a program that prints the contents of the first sector of two copies of FAT for a 12-bit or a 16-bit FAT. On similar lines it can be extended to work for a 32-bit FAT.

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

Each disk contains two copies of FAT. In the function fat_info( ) the starting sector of each copy of FAT is determined. Next, the function read_fat_info( ) is called for reading and displaying contents of each FAT copy. Since each copy contains several entries, we have displayed only the first 16 entries for a 12-bit & 16-bit FAT. The organization of the FAT types is shown in Figure 7.3.

### 12-bit FAT

| 8 bits | 8 bits | 8 bits |
| :---: | :---: | :---: |
| E2 E3 | O3 E1 | O1 O2 |

### 16-bit FAT

| 8 bits | 8 bits | 8 bits | 8 bits |
| :---: | :---: | :---: | :---: |
| E3 E4 | E1 E2 | O3 O4 | O1 O2 |

### 32-bit FAT

| 8 bits | 8 bits | 8 bits | 8 bits | 8 bits | 8 bits | 8 bits | 8 bits |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| E7 E8 | E5 E6 | E3 E4 | E1 E2 | O7 O8 | O5 O6 | O3 O4 | O1 O2 |

## Figure 7.3 Organization of different FAT systems.

For a 32-bit FAT the seven nibbles (a nibble is a group of 4 bits) E1-E2-E3-E4-E5-E6-E7-E8 form the even entry. Note that the arrangement of these nibbles is E7-E8-E5-E6-E3-E4-E1-E2 because the lower byte is always stored in memory earlier than the higher byte. This means if the value of the 4-byte FAT entry is ABCD, it would be stored as DCBA. The odd entry is represented using the set of nibbles O1-O2-O3-O4-O5-O6-O7-O8. In reality the nibble E8 and O8 don't contribute to the cluster number since each entry in the 32-bit FAT is only 28 bits long.

On similar lines in a 16-bit FAT the four nibbles E1-E2-E3-E4 form the even entry whereas the set O1-O2-O3-O4 form the odd entry. Similarly, the even and odd entries in a 12-bit FAT are formed by E1-E2-E3 and O1-O2-O3 respectively. Picking up the values present in odd or even entries from a 32-bit FAT or a 16-bit FAT a relatively simple job. However, to pick up the values from a 12-bit FAT we have to use bitwise operators to discard one nibble out of a group of 4 nibbles. This is done in our program through the functions getfat_12( ) given below.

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
