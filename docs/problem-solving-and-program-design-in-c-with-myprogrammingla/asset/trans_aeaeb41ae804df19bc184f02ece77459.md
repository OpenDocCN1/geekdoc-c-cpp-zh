

to store four characters as to store the internal binary representation of the type int value (four bytes versus two).

Using a binary file has another advantage. Each time we write a type double value to a text file, the computer must convert this value to a character string whose precision is determined by the placeholder in the format string. A loss of precision may result.

There is a negative side to binary file usage, however. A binary file created on one computer is rarely readable on another type of computer. Since a binary file can be read only by a specialized computer program, a person cannot proofread the file by printing it out or by examining it in a word processor. Furthermore, a binary file cannot be created or modified in a word processor, so a program that expects binary file input cannot be tested until the program produces the needed binary file is complete.

The stdio library includes an input function fread that is comparable to fwrite. Function fread also requires four arguments:

- 1. Address of first memory cell to fill.
- 2. Size of one value.
- 3. Maximum number of elements to copy from the file into memory.
- 4. File pointer to a binary file opened in mode "rb" using function fopen.

Function fread returns as its value an integer indicating how many elements it successfully copied from the file. This number will be less than the value of the third argument of fread if EOF is encountered prematurely.

It is very important not to mix file types. A binary file created (written) using fwrite must be read using fread. A text file created using fprintf must be read using a text file input function such as fscanf.

Table 11.5 compares the use of text and binary files for input and output of data of various types. The statements in both columns assume the following constant macros, type definition, and variable declarations.

```c
#define STRSIZ 10
#define MAX 40
typedef struct {
   char name[STRSIZ];       /* equatorial diameter in km */
   double diameter;         /* number of moons */
   int moons;               /* years to orbit sun once */
   double orbit_time,       /* hours to complete one */
          rotation_time;    /* revolution on axis */
} planet_t;
...
double nums[MAX], data;
planet_t a_planet;
int i, n, status;
FILE *plan_bin_inp, *plan_bin_outp, *plan_txt_inp, *plan_txt_outp;
FILE *doub_bin_inp, *doub_bin_outp, *doub_txt_inp, *doub_txt_outp;
```

| 示例 | 文本文件 I/O | 二进制文件 I/O | 用途 |
|---|---|---|---|
| 1 | `plan_txt_inp = fopen("planets.txt", "r");`<br>`doub_txt_inp = fopen("nums.txt", "r");` | `plan_bin_inp = fopen("planets.bin", "rb");`<br>`doub_bin_inp = fopen("nums.bin", "rb");` | 以输入方式打开行星文件和数字文件，保存文件指针以供输入函数调用使用。 |
| 2 | `plan_txt_outp = fopen("pl_out.txt", "w");`<br>`doub_txt_outp = fopen("nm_out.txt", "w");` | `plan_bin_outp = fopen("pl_out.bin", "wb");`<br>`doub_bin_outp = fopen("nm_out.bin", "wb");` | 以输出方式打开行星文件和数字文件，保存文件指针以供输出函数调用使用。 |
| 3 | `fscanf(plan_txt_inp,`<br>`    "%s%s%lf",`<br>`    a_planet.name,`<br>`    a_planet.diameter,`<br>`    a_planet.moons,`<br>`    a_planet.rotation_time,`<br>`    a_planet.orbit_time);` | `fread(&a_planet,`<br>`    sizeof(planet_t),`<br>`    1, plan_bin_inp);` | 从数据文件中将一个行星结构体复制到内存中。 |
| 4 | `fprintf(plan_txt_outp,`<br>`    "%s %e %e %e",`<br>`    a_planet.name,`<br>`    a_planet.diameter,`<br>`    a_planet.moons,`<br>`    a_planet.rotation_time,`<br>`    a_planet.orbit_time);` | `fwrite(&a_planet,`<br>`    sizeof(planet_t),`<br>`    1, plan_bin_outp);` | 将一个行星结构体写入输出文件。 |

| 示例 | 文本文件 I/O | 二进制文件 I/O | 用途 |
|---|---|---|---|
| 5 | `for (i = 0; i < MAX; ++i)<br>    fscanf(doub_txt_inp,`<br>    "%lf", &nums[i]);` | `fread(nums, sizeof(double),`<br>    MAX, doub_bin_inp);` | 从输入文件中将类型 double 的值填充到数组 nums 中。 |
| 6 | `for (i = 0; i < MAX; ++i)<br>    fprintf(doub_txt_out,`<br>    "%s\n", nums[i]);` | `fwrite(nums, sizeof(double),`<br>    MAX, doub_bin_out);` | 将数组 nums 的内容写入输出文件。 |
| 7 | `n = 0;<br>for (status =<br>     fscanf(doub_txt_inp,`<br>            "%lf", &data);<br>     status != EOF &&<br>     n < MAX;<br>     status =<br>     fscanf(doub_txt_inp,`<br>            "%lf", &data));<br>     nums[n++] = data;` | `n = fread(nums,`<br>            sizeof(double),<br>            MAX, doub_bin_inp);` | 直到遇到 EOF 为止将数据填充到 nums 中，并将 n 设置为存储的值的数量。 |
| 8 | `fclose(plan_txt_inp);<br>fclose(plan_txt_outp);<br>fclose(doub_txt_inp);<br>fclose(doub_txt_outp);` | `fclose(plan_bin_inp);<br>fclose(plan_bin_out);<br>fclose(doub_bin_inp);<br>fclose(doub_bin_out);` | 关闭所有输入和输出文件。 |

In Example 1 of Table 11.5, we use fopen to open our input files, and we store the file pointers returned by fopen in variables of type FILE*. Notice that the form of the call to fopen for opening a binary file differs from the call for opening a text file only in the value of the mode (second argument). In fact, even this difference is optional. Also, notice that the type of the file pointer does not vary. We see a similar situation in the opening of output files in Example 2. One consequence of this similarity is that the ability of the C compiler and run-time support system to detect misuse of a file pointer is severely limited. It is the programmer's responsibility to keep track of which type of file each file pointer accesses and to use the right I/O function at the right time.

In Examples 3 and 4 of Table 11.5, we compare input/output of a user-defined structure type as it is done with text and binary files. In Examples 5 and 6, we see input/output of an array of type double values. In the text file code, array elements are scanned or written one at a time in an indexed loop. When we use a binary file, we can fill the array from or copy it to the file using just one call to fread or fwrite. We see that the calls used to read/write array nums provide the size of one array element as the second argument to fread or fwrite and the number of array elements to process as the third argument. Example 7 demonstrates partially filling array nums and setting n to the number of elements filled. Example 8 shows that all files—binary or text, input or output—are closed in the same way.

## 第 11.2 节练习

### 自我检查

- 1. 假设所示环境，完成以下语句使其有效：

```c
#define NAME_LEN 50
#define SIZE 30

typedef struct {
    char name[NAME_LEN];
    int age;
    double income;
} person_t;

. . .

int num_err[SIZE];
person_t *x;

FILE /* binary files */
FILE *nums_txt_inp, *psn_txt_inp, *psn_txt_output;
/* text files */
nums_inp = fopen("nums.bin", "rb");
nums_txt_inp = fopen("nums.txt", "r");
psn_inp = fopen("persons.bin", "rb");
psn_txt_inp = fopen("persons.txt", "r");
psn_txt_output = fopen("persons.txt", "w");
pan_outut = fopen("persout.txt", "w");
nums_out = fopen("numsout.bin", "wb");
```

- a. fread(________, sizeof(person_t), 1,
- b. fscanf(psn_txt , ________, "%s", ________);
- c. fwrite(sexec, ________, 1, psn ________);
- d. fwrite(num_err, ________, ________,
   nums_out);
- e. fread(&num_err[3], ________,
   nums_inp);
- f. fprintf(psn_txt_output, "%s %d %f\n", ________,
   ________);

### 编程

- 1. 编写一个函数 `fread_units`，它与通用度量换算程序（参见图 10.12）中的 `load_units` 函数类似，但假设单位换算数据已存储为二进制文件。该函数应提示用户输入二进制文件的名称，打开文件，并获取最多 `unit_max` 个类型 `unit_t` 的值以放入数组 `units`。请务必将数组已用部分的大小返回给调用函数。

## 11.3 搜索数据库

> database 一个庞大的电子文件，可以使用主题词或关键字快速搜索

将数据与记录文件进行计算机匹配是一种常见做法。例如，许多房地产公司维护着大量的房源文件。房地产经纪人可以处理该文件，为客户找到理想的房产。同样，邮购公司会购买关于潜在客户的大量信息文件。这些大型数据文件称为数据库。在本节中，我们将编写一个程序来搜索数据库，找到所有与拟议的一组要求匹配的记录。

