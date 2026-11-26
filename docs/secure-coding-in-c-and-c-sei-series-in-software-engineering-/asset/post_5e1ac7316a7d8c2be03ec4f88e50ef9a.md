
FILE *fmemopen(
void * restrict buf, size_t size, const char * restrict mode
);
FILE *open_memstream(
char ** restrict bufp, size_t * restrict sizep
);

```c
#include <stdio.h>

int main(void) {
    char *buf;
    size_t size;
    FILE *stream;

    stream = open_memstream(&buf, &size);
    if (stream == NULL) { /* handle error */ };
    fprintf(stream, "hello");
    fflush(stream);
    printf("buf = '%s', size = %zu\n", buf, size);
    fprintf(stream, ", world");
    fclose(stream);
    printf("buf = '%s', size = %zu\n", buf, size);
    free(buf);
    return 0;
}
```

```cpp
#include <iostream>
#include <string>
using namespace std;

int main(void) {
    string str;

    cin >> str;
    cout << "str 1: " << str << '\n';
}
```

```cpp
string::iterator i;
for (i = str.begin(); i != str.end(); ++i) {
    cout << *i;
}
```

```cpp
char input[];
string email;
string::iterator loc = email.begin();
// copy into string converting "'" to " "
for (size_t i=0; i < strlen(input); i++) {
    if (input[i] != '.') {
        email.insert(loc++, input[i]); // invalid iterator
    }
    else email.insert(loc++, ' '); // invalid iterator
}
```

```cpp
char input[];
string email;
string::iterator loc = email.begin();
// copy into string converting "," to " "
for (size_t i = 0; i < strlen(input); ++i) {
  if (input[i] != ';') {
    loc = email.insert(loc, input[i]);
  }
  else loc = email.insert(loc, ' ');
  ++loc;
}
```

```cpp
string bs("01234567");
try {
  size_t i = f();
  bs.at(i) = '\0';
}
catch (out_of_range& oor) {
  cerr << "Out of Range error: " << oor.what() << '\n';
}
```

```c
char buf[LINE_MAX];
int ch;
char *p;
if (fgets(buf, sizeof(buf), stdin)) {
/* fgets succeeds, scan for newline character */
p = strchr(buf, '\n');
if (p) {
*p = '\0';
}
else {
/* newline not found, flush stdin to end of line */
while (((ch = getchar()) != '\n')
&& !feof(stdin)
&& !ferror(stdin)
);
};
}
else {
/* fgets failed, handle error */
}
```

```c
char buf[BUFSIZ];
int ch;
int index = 0;
int chars_read = 0;

while (((ch = getchar()) != '\n')
    && !feof(stdin)
    && !ferror(stdin))
{
    if (index < BUFSIZ-1) {
        buf[index++] = (unsigned char)ch;
    }
    chars_read++;
} /* end while */
buf[index] = '\0'; /* null-terminate */
if (feof(stdin)) {
    /* handle EOF */
}
if (ferror(stdin)) {
    /* handle error */
}
if (chars_read > index) {
    /* handle truncation */
}
```

```c
char buf[BUFSIZ];

if (gets_s(buf, sizeof(buf)) == NULL) {
/* handle error */
}
```

```c
int ch;
char *p;
size_t buffer_size = 10;
char *buffer = malloc(buffer_size);
ssize_t size;

if ((size = getline(&buffer, &buffer_size, stdin)) == -1) {
    /* handle error */
    } else {
    p = strchr(buffer, '\n');
    if (p) {
    *p = '\0';
    } else {
    /* newline not found, flush stdin to end of line */
    while (((ch = getchar()) != '\n')
        && !feof(stdin)
        && !ferror(stdin)
        );
    }
}

/* ... work with buffer ... */

free(buffer);
```

```c
dest = (char *)malloc(strlen(source) + 1);
if (dest) {
  strcpy(dest, source);
} else {
  /* handle error */
  ...
}
```

```c
size_t strlcpy(char *dst, const char *src, size_t size);
size_t strlcat(char *dst, const char *src, size_t size);
```

```c
errno_t strcpy_s(
char * restrict s1, rsize_t s1max, const char * restrict s2
);
```

```c
errno_t strcpy_s(
  char * restrict s1,
  rsize_t s1max,
  const char * restrict s2
  )
  {
  errno_t rc = -1;
  const char *msg;
  rsize_t s2len = strnlen_s(s2, s1max);
  // Verify runtime constraints
  if ((s1 != NULL) && (s2 != NULL)
      && (s1max <= RSIZE_MAX)
      && (s1max != 0)
      && (s2len <= s1max - 1)
      && !overlap(s1, s1max, s2, s2len)) // s1 s2 no overlap
  {
    while (*s1++ = *s2++);
    rc = 0;
  }
  // Runtime constraints violated, make dest string empty
  if ((s1 != NULL) && (s1max > 0) && (s1max <= RSIZE_MAX)) {
    s1[0] = '\0';
  }
  // Now call the handler
  _rtc_fail(__func__, msg, NULL);
  return(rc);
  }
```

```c
char *strncpy(
char * restrict s1, const char * restrict s2, size_t n
);
```

```c
strncpy(dest, source, dest_size - 1);
dest[dest_size - 1] = '\0';
```

```c
char *strncat(
char * restrict s1, const char * restrict s2, size_t n
);
```

```c
strncpy(record, user, MAX_STRING_LEN - 1);
strncat(record, cpw, MAX_STRING_LEN - 1);
```

```c
errno_t strncpy_s(
char * restrict s1,
rsize_t s1max,
const char * restrict s2,
rsize_t n
);
```

```c
char src1[100] = "hello";
char src2[7] = {'g', 'o', 'o', 'd', 'b', 'y', 'e'};
char dst1[6], dst2[5], dst3[5];
errno_t r1, r2, r3;
```

```c
errno_t strncat_s(
char * restrict s1,
rsize_t s1max,

const char * restrict s2,
rsize_t n
);
```

```c
strncat_s(dest, sizeof dest, src, sizeof dest - strnlen_s(dest, sizeof dest) - 1);
```

```c
void f(const char *arg) {
  char buff[100];
  if (strlen(arg) >= sizeof(buff)) {
    abort();
  }

  strcpy(buff, arg);
  /* ... */
}
```

```c
struct V { char buf1[10]; int b; char buf2[10]; } var;
void *ptr = &var.b;
```

| Function | Function | Function | Function | Function |
|----------|----------|----------|----------|----------|
| memcpy() | strcpy() | strcat() | sprintf() | vsprintf() |
| memmove() | strncpy() | strncat() | snprintf() | vsnprintf() |
| memset() | fprintf() | vfprintf() | printf() | vprintf() |

```c
__attribute__ ((__nothrow__)) memcpy(
void * __restrict __dest,
__const void * __restrict __src,
size_t __len
)
{
return __memcpy_chk(
__dest, __src, __len, __builtin_object_size(__dest, 0)
);
}
```

```c
char dest[BUFFER_SIZE];
char *src = /* valid pointer */;
size_t src_end = __builtin_object_size(src, 0);
if (src_end == (size_t) -1 && /* don't know if src is too big */
    strlen(src) < BUFFER_SIZE) {
    strcpy(dest, src);
} else if (src_end <= BUFFER_SIZE) {
    strcpy(dest, src);
} else {
    /* src would overflow dest */
}
```

```c
char *__builtin_strcpy_chk(char *dest, const char *src,
size_t dest_end)
```

```c
BOOL __cdecl EnableNX(void) {
    HMODULE hK = GetModuleHandleW(L"KERNEL32.DLL");
    BOOL (WINAPI *pfnSetDEP)(DWORD);

    *(FARPROC *) &pfnSetDEP =
        GetProcAddress(hK, "SetProcessDEPPolicy");
    if (pfnSetDEP)
        return (*pfnSetDEP)(PROCESS_DEP_ENABLE);
    return(FALSE);
}
```

```c
PVOID pBuff = VirtualAlloc(NULL,4096,MEM_COMMIT,PAGE_READWRITE);
if (pBuff) {
// Copy executable ASM code to buffer
memcpy_s(pBuff, 4096);

// Buffer is ready so mark as executable and protect from writes
DWORD dwOldProtect = 0;
if (!VirtualProtect(pBuff,4096,PAGE_EXECUTE_READ,&dwOldProtect)
) {
// error
} else {
// Call into pBuff
}
VirtualFree(pBuff,0,MEM_RELEASE);
}
```

```c
char *substring_before(char *s, size_t n, char c) {
for (int i = 0; i < n; ++i)
    if (s[i] == c) {
        s[i] = '\0';
        return s;
    }
s[0] = '\0';
return s;
}
```

```c
static int GLOBAL_INIT = 1; /* data segment, global */
static int global_uninit; /* BSS segment, global */

int main(int argc, char **argv) { /* stack, local */
  int local_init = 1; /* stack, local */
  int local_uninit; /* stack, local */
  static int local_static_init = 1; /* data seg, local */
  static int local_static_uninit; /* BSS segment, local */
  /* storage for buff_ptr is stack, local */
  /* allocated memory is heap, local */
  int *buff_ptr = (int *)malloc(32);
}
