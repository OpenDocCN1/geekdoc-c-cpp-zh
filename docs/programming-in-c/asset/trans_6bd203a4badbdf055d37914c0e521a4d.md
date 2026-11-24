
```
printf("One\n");
else
if (a == 2)
printf("Two\n");
else
if (a == 3)
printf("Three\n");
else
if (a == 4)
printf("Four\n");
else
printf("Illegal character\n");
printf("enter 'c' if you want to continue\n");
printf("or any other character to end\n");
ch=getche();
if (ch!='c')
printf("End of Session");
}
}
```

程序运行结果
Enter a digit 1 to 4
3
Three
Enter 'c' if you want to continue
or any other character to end
c
Enter a digit 1 to 4
1
One
Enter 'c' if you want to continue
or any other character to end
c
Enter a digit 1 to 4
2
Two
Enter 'c' if you want to continue
or any other character to end
End of Session

我们为此练习费了很大劲。然而，假设我们想要获取一个不超过9的一位数字，并用单词打印其值，这就会变得更加复杂。在这样的情况下，switch语句非常有用。switch语句的语法如下。

```
switch (expression)
{
case constant or expression : statements
case constant or expression : statements
default : statements }
```

当遇到switch关键字时，会对相关表达式求值。程序现在会查找与表达式值匹配的case。执行然后从与匹配的case对应的语句开始。每个case都必须配有整数表达式，且这些表达式必须是唯一的，否则程序将不知道从哪里开始。例如，如果前两个case如下所示：

```
case 10 : s1;
case 10 : s2;
```

那么当switch表达式的值为10时，程序将不知道是执行s1还是s2。因此，case关键字后面的常量表达式都应该是唯一的。可能会出现没有任何常量表达式与switch表达式匹配的情况，在这种情况下将执行default语句。因此，switch允许将程序执行分支到适当的位置。下面给出了一个用单词打印数字值的程序：

```
/*Example E7x13
converts the digits 0-9 into words*/
#include <stdio.h>
#include <conio.h>
int main()
{
 int a;
 char ch = 'c';
 while (ch=='c')
 {
 printf("\n\nEnter a digit 0 to 9\n");
 scanf("%d",&a);
 switch(a)
 {
 case 0:printf("Zero\n");
 break;
 case 1:printf("One\n");
 break;
 case 2:printf("Two\n");
 break;
 case 3:printf("Three\n");
 break;
 case 4:printf("Four\n");
 break;
 case 5:printf("Five\n");
 break;
 case 6:printf("Six\n");
 break;
 case 7:printf("Seven\n");
 break;
 case 8:printf("Eight\n");
 break;
case 9:printf("Nine\n");
break;
default:printf("Illegal character\n");
}
printf("Enter 'c' if you want to continue\n");
printf("or any other character to end\n");
ch=getche();
if (ch!='c')
printf("End of Session");
}
}
```

程序运行结果
Enter a digit 0 to 9
6
Six
enter 'c' if you want to continue
or any other character to end
c
Enter a digit 0 to 9
7
Seven
enter 'c' if you want to continue
or any other character to end
End of Session

本示例中也使用了do...while概念。程序首先进入do循环。循环执行后，程序会提示您输入c以继续，或输入任何其他字符以结束程序。如果输入c，程序将继续。因此，如果要退出，可以按任何其他字母，例如n。如果按n，程序会立即停止。这是使用do...while循环的正确方式。

现在来分析switch。程序要求输入0到9的一个数字。输入的数字存储在变量a中。如果a = 5，则程序转到case 5。随后打印值'Five'，然后执行break。如果按8，则case 8匹配，'Eight'将被打印。

## break语句

假设从程序中删除了所有break语句。那么如果按1，将打印'One'，并且随后的所有语句都将被执行。这意味着将打印'Two'、'Three'等，一直到'Nine'。如果输入7，它将从'Seven'开始打印所有数字，这不是我们想要的。因此引入了break语句。打印数字值后，break语句将程序带到switch语句的末尾。末尾就是switch对应的右花括号，位于default printf语句之后。因此，switch和break的组合起到了关键作用。

假设输入的字符不是0到9，则没有任何case匹配。因此将执行default。程序将打印“illegal character”。default是可选的，即使没有default，当没有找到匹配项时，程序也不会执行任何操作就退出switch语句。

case语句不需要按任何特定顺序排列。default可以放在case 0之前，case可以按任何顺序出现。通过do语句，程序可以按您想要的时间执行。如果没有do，程序将只执行一次。do...while对于使其成为迭代程序是必要的。

因此，每个switch语句都包含以表达式形式的条件。表达式也可以是单个变量，如本例所示。表达式将在程序执行时求值，并且必须是整数。然后根据值，它会转到一个case标签，这类似于goto语句中的标签。标签应与表达式的值匹配。

除非在执行特定case对应的语句组后，通过break等语句使程序退出，否则程序将从那时起执行程序中的所有语句。这一点应当注意。因此，程序员必须指定结束位置。在if...else的情况下，同样在switch的情况下，开始和结束的位置都很明确。程序从满足条件的case的开头开始，但在switch的底部结束，除非另有规定。它还会执行default之后的语句。它当然不会在意关键字。这就是使用break语句的原因，因为我们不希望程序执行无关的语句。

在default之后也包含break语句是良好的编程实践。如果在开始时没有这样做，在以后向default之后添加更多case语句时，缺少break会导致问题。每当执行default时，如果default之后没有包含break，那么所有随后的语句（即使它们属于其他case）也都会被执行。

现在可以将程序扩展为用单词打印最多99的数字值。这使得它更加复杂，因为单词在十九之前都是唯一的。下面给出了一个用于完成该任务的程序。该程序使用do...while进行循环。

```
/*Example E7x14
to print out in words the value
of a number typed in the range 1-99*/
#include <stdio.h>
#include<conio.h>
int main()
{
 int num,m,ch='y';
 do
 {
 printf("Type a number 1 to 99\n");
 scanf("%d",&num);
 if ( (num >0) && (num <100) )
 /*only if the number is within the valid range 0 to 99 the
 following will be executed*/
 {
 if (num >= 20)
 {
 m=num/10;
 switch(m)
 {
 case 2:printf("TWENTY ");
 break;
 case 3:printf("THIRTY ");
 break;
 case 4:printf("FORTY ");
 break;
 case 5:printf("FIFTY ");
 break;
 case 6:printf("SIXTY ");
 break;
 case 7:printf("SEVENTY ");
 break;
 case 8:printf("EIGHTY ");
 break;
 case 9:printf("NINETY ");
 break;
 }
 if (num >20)
 num %= 10;
 switch(num)
 {
 case 1:printf("ONE\n");
 break;
 case 2:printf("TWO\n");
 break;
 case 3:printf("THREE\n");
 break;
 case 4:printf("FOUR\n");
 break;
 case 5:printf("FIVE\n");
 break;
 case 6:printf("SIX\n");
 break;
 case 7:printf("SEVEN\n");
 break;
 case 8:printf("EIGHT\n");
 break;
 case 9:printf("NINE\n");
 break;
 case 10:printf("TEN\n");
 break;
 case 11:printf("ELEVEN\n");
 break;
 case 12:printf("TWELVE\n");
 break;
 case 13:printf("\nTHIRTEEN\n");
 break;
 case 14:printf("\nFOURTEEN\n");
 break;
 case 15:printf("\nFIFTEEN\n");
 break;
 case 16:printf("\nSIXTEEN\n");
 break;
 case 17:printf("\nSEVENTEEN\n");
 break;
 case 18:printf("\nEIGHTEEN\n");
 break;
 case 19:printf("\nNINETEEN\n");
 break;
 }
 else
 printf("\nnumber outside range\n");
 printf("\nenter y if you want to continue\n");
 ch=getche();
 if (ch!='y')
 printf("\nEnd of session");
 }
 while (ch=='y') ;
 }
}
```

程序运行结果
Type a number 1 to 99
123
number outside range
enter y if you want to continue
y
Type a number 1 to 99
78
SEVENTY EIGHT
enter y if you want to continue
y
Type a number 1 to 99
6
SIX
enter y if you want to continue
n
End of session

### 它是如何工作的？

会检查输入的数字。如果它是20或以上，则会发生以下操作。例如，假设输入的数字是64。它 >= 20。

因此，m = num/10 将使m为6。因此，将打印SIXTY（末尾带有一个空格），对应于case 6。

现在，由于num > 20，第二个if条件将为真。
