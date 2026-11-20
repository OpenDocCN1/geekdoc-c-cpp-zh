```
setlocale ( LC_ALL, "" );
wchar_t ch = L'अ' ;
wchar_t str[] = { 2309, 2310, 2311, 2312, 2313, 2314, 2315 } ;
wchar_t *strhin[] = { 0x0905, 0x0906, 0x0907, 0x0908, 0x0909 } ;
wprintf ( L"%ls\n", sizeof ( ch ) ) ;
wprintf ( L"%ls\n", ch ) ;
wprintf ( L"%ls\n\r\n", str ) ;
wprintf ( L"%ls\n\r\n", strhin ) ;
return 0 ;
}
```

Here is the output of the program...

```
4
अ
अआइईउऊऋ
अआइईउ
```

Three important points to note here are as follows:

+   (a) Size of wchar_t for the implementation on which I executed this program is 4 bytes. You may get a different answer.

+   (b) A program's locale defines its character set, date and time formatting conventions, monetary conventions, decimal formatting conventions, etc. The default locale of a C program is C (also known as POSIX) which is ASCII-only. We need to add a call the function setlocale ( LC_ALL, "" ) to set the locale. This indicates that all parts of the locale should be set according to the environment variables.

+   (c) In Unicode every character is assigned an integer value called code point. Code points for characters अ आ इ ई उ ऊ ऋ of Devanagari script are 2309, 2310, 2311, 2312, 2313, 2314, 2315.

# Storage Classes Revisited

In Chapter 11 we learnt about storage classes auto, register, static and extern. To keep things simple that chapter obscured a few facts. It is time to come clean on that. Before we begin our discussion on storage classes let us understand the meanings of 'Translation unit', 'Scope' and 'Linkage'.