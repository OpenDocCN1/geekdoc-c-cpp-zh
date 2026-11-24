

| 行 | Prog 9-23.c | 输出窗口 |
|---|---|---|
| 1 | //Passing and returning structure objects by address/reference | 请输入第1个数的实部和虚部：2 -3 |
| 2 | #include<stdio.h> | 请输入第2个数的实部和虚部：4 5 |
| 3 | struct complex | 它们乘积的结果是 23-2i |
| 4 | { | |
| 5 | int re; | |
| 6 | int im; | |
| 7 | }; | |
| 8 | struct complex mult_complex(struct complex *, struct complex *); | |
| 9 | main() | |
| 10 | { | |
| 11 | struct complex no1, no2, no3; | |
| 12 | printf("Enter the real and imaginary parts of 1st number:\n"); | |
| 13 | scanf("%d %d",&no1.re,&no1.im); | |
| 14 | printf("Enter the real and imaginary parts of 2nd number:\n"); | |
| 15 | scanf("%d %d",&no2.re,&no2.im); | |
| 16 | no3=mult_complex(&no1,&no2); | |
| 17 | if(no3.im<0) | |
| 18 | printf("The result of their multiplication is %d%di\n",no3.re,no3.im); | |
| 19 | else | |
| 20 | printf("The result of their multiplication is %d+%di\n",no3.re,no3.im); | |
| 21 | } | |
| 22 | struct complex mult_complex(struct complex * a, struct complex * b) | |
| 23 | { | |
| 24 | struct complex temp; | |
| 25 | temp.re=a->re*b->re-a->im*b->im; | |
| 26 | temp.im=a->re*b->im+a->im*b->re; | |
| 27 | //It is invalid to write temp=a*b | |
| 28 | return temp; | |
| 29 | } | |
| | | 输出窗口（第二次执行） |
| | | 请输入第1个数的实部和虚部：-2 -3 |
| | | 请输入第2个数的实部和虚部：4 -5 |
| | | 它们乘积的结果是 -23-2i |
| | | 备注： |
| | | • 在第16行，结构体对象no1和no2通过地址/引用传递给函数mult_complex |

### Prog 9-23 | 通过地址/引用将结构体对象传递给函数的示例程序

通过地址/引用将结构体对象传递给函数的可观察要点如下：

- 1. 这种将结构体对象传递给函数的方法比按值传递结构体对象的先前方法更好（即更高效）。
- 2. 在这种传递结构体对象的方法中，不是传递整个结构体对象，而是只传递结构体对象的地址。因此，这种结构体传递方法需要较少的数据移动。
- 3. 由于结构体对象是通过地址传递的，因此在被调用函数中对形参所指向对象所做的更改会反映回调用函数。程序9-24中的代码片段说明了这一事实。

| 行 | Prog 9-24.c | 输出窗口 |
|---|---|---|
| 1 | //Taking reflection of a point about a line inclined at 45° to the x-axis | 请输入点的x和y坐标：4 7 |
| 2 | #include<stdio.h> | 反射点的x和y坐标：(7.4) |
| 3 | struct point | |
| 4 | { | |
| 5 | int x; | 备注： |
| 6 | int y; | • 对结构体对象所做的更改 |
| 7 | }; | 在被调用函数reflectpoint中 |
| 8 | reflectpoint(struct point *); | 会反映回调用函数 |
| 9 | main() | main |
| 10 | { | |
| 11 | struct point pt; | |
| 12 | printf("Enter the x and y coordinates of the point \n"); | |
| 13 | scanf("%d %d", &pt.x, &pt.y); | |
| 14 | reflectpoint(&pt); | |
| 15 | printf("The x and y coordinates of the reflected point (%d %d)\n", pt.x, pt.y); | |
| 16 | } | |
| 17 | reflectpoint(struct point *pt) | |
| 18 | { | |
| 19 | int temp; | |
| 20 | temp = pt->x; | |
| 21 | pt->x = pt->y; | |
| 22 | pt->y = temp; | |
| 23 | } | |

### 程序9-24 | 说明通过地址/引用传递结构体对象用法的程序

## 9.7 typedef 和结构体

在9.2.2节中，我们已经看到，可以使用关键字struct，后跟已定义结构体类型的标记名和要声明的对象的标识符名来声明结构体对象。在声明结构体对象时使用关键字struct有时会显得有些不便。在第7章中，我们已经看到，存储类说明符typedef可以用于创建语法上方便的名称（即别名）。因此，可以使用此类为已定义的结构体类型创建别名，以便在声明结构体对象时不需要反复使用关键字struct。程序9-25中的代码类型说明了与结构体一起使用typedef存储类说明符的用法。

| 行 | Prog 9-25.c | 输出窗口 |
|---|---|---|
| 1 | //Use of typedef to create an alias for a structure type | 请输入第一个人的详细信息： |
| 2 | #include<stdio.h> | 请输入该人的名：Sam |
| 3 | typedef struct name | 请输入该人的姓：Mane |
| 4 | { | 请输入手机号码：9870096371 |
| 5 | char first_name[20]; | 请输入第二个人的详细信息： |
| 6 | char last_name[20]; | 请输入该人的名：Mani |
| 7 | } NAME; | 请输入该人的姓：Kumar |
| 8 | struct phonebook_entry | 请输入手机号码：9922134654 |
| 9 | { | 电话簿中的记录如下： |
| 10 | NAME person_name; | ---------------------------------------- |
| 11 | char mobile_no[11]; | Sam Mane: 9870096371 |
| 12 | }; | Mani Kumar: 9922134654 |
| 13 | typedef struct phonebook_entry PH_ENTRY; | |
| 14 | main() | |
| 15 | { | * 存储类说明符typedef用于命名新类型或重命名旧类型 |
| 16 | PH_ENTRY p1, p2; | * 在第3行，它用于命名新类型 |
| 17 | printf("Enter the details of the first person:\n"); | * 在第13行，它用于重命名已定义的类型struct phonebook_entry |
| 18 | printf("Enter the first name of the person:\n"); | |
| 19 | gets(p1.person_name.first_name); | |
| 20 | printf("Enter the last name of the person:\n"); | |
| 21 | gets(p1.person_name.last_name); | |
| 22 | printf("Enter the mobile number:\n"); | |
| 23 | gets(p1.mobile_no); | |
| 24 | | |
| 25 | printf("Enter the details of the second person:\n"); | |
| 26 | printf("Enter the first name of the person:\n"); | |
| 27 | gets(p2.person_name.first_name); | |
| 28 | printf("Enter the last name of the person:\n"); | |
| 29 | gets(p2.person_name.last_name); | |
| 30 | printf("Enter the mobile number:\n"); | |
| 31 | gets(p2.mobile_no); | |
| 32 | | |
| 33 | printf("\n\nRecords in the phone book are:\n"); | |
| 34 | printf("------------------------------------\n"); | |
| 35 | printf("%s %s %s %s %s %s %s %s %s %s %s %s %s %s %s %s", p1.person_name.first_name, | |
| 36 | p1.person_name.last_name, p1.mobile_no, | |
| 37 | p2.person_name.first_name, | |
| 38 | p2.person_name.last_name, p2.mobile_no); | |
| 39 | } | |

### 程序9-25 | 说明使用存储类说明符typedef来命名和重命名结构体类型的程序

typedef名称，即创建的别名可以与结构体名称相同。程序9-26中的代码片段说明了这一事实。

| 行 | Prog 9-26.c | 输出窗口 |
|---|---|---|
| 1 | //Alias name can be same as structure name | 请输入该人的名和姓： |
| 2 | #include<stdio.h> | Arvind Mishra |
| 3 | struct name | 该人的姓名是 Arvind Mishra |
| 4 | { | 备注： |
| 5 | char first_name[20]; | * 在C语言中，不允许在不使用关键字struct的情况下，使用已定义结构体类型的标记名来声明该结构体类型的对象 |
| 6 | char last_name[20]; | * 然而，在C++中，这种严格性被放宽了。 |
| 7 | }; | |
| 8 | typedef struct name; /* typedef name is same as structure tag-name */ | |
| 9 | main() | |
| 10 | { | |
| 11 | name person; | |
| 12 | printf("Enter the first name and the last name of the person:\n"); | |
| 13 | scanf("%s %s",person.first_name,person.last_name); | |
| 14 | printf("The name of the person is %s %s",person.first_name,person.last_name); | |
| 15 | } | |

### 程序9-26 | 说明使用存储类说明符typedef的程序

