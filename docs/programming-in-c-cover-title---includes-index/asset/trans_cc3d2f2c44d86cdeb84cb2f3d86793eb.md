

## Program 9 | 输入字符串并统计字符串中特定单词出现的次数

| 行 | PE 6-9.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Counting the number of occurrences of a particular word in a string | 输入字符串。 |
| 2 | #include<stdio.h> | 愚者不知自己的过错，尽管这些过错人尽皆知 |
| 3 | #include<string.h> | 输入单词： |
| 4 | main() | are |
| 5 | { | 字符串中单词 'are' 出现了 2 次 |
| 6 | char str[200],word[20],temp[20]; | 输出窗口 |
| 7 | int i=0,j=0,count=0; | (第二次执行) |
| 8 | printf("Enter a string\n"); | 输入字符串： |
| 9 | gets(str); | 你不能指望一切都完全合乎你的心意 |
| 10 | printf("Enter the word\n"); | 输入单词： |
| 11 | gets(word); | are |
| 12 | while(str[i]!='\0') | 字符串中不存在单词 "are" |
| 13 | { | |
| 14 | while(str[i]!= ' '&& str[i]!='\0') | |
| 15 | { | |
| 16 | temp[j]=str[i]; | |
| 17 | j++; | |
| 18 | } | |
| 19 | temp[j]='\0'; | |
| 20 | if(str[i]=='\0') | |
| 21 | { | |
| 22 | i++;j=0; | |
| 23 | } | |
| 24 | if(strcmp(temp,word)==0) | |
| 25 | count++; | |
| 26 | } | |
| 27 | if(count==0) | |
| 28 | printf("The word '%s' does not exist in the string",word); | |
| 29 | else | |
| 30 | printf("The word '%s' exists %d times in the string",word,count); | |
| 31 | } | |

## Program 10 | 输入字符串并统计字符串中特定子串出现的次数

| 行 | PE 6-10.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Counting the occurrences of a particular string in the string | 输入字符串： |
| 2 | #include<stdio.h> | 不要试图成为一个成功的人，而要试图成为一个有价值的人 |
| 3 | #include<string.h> | 输入要搜索的字符串： a man of |
| 4 | main() | 字符串 'a man of' 存在 2 次 |
| 5 | { | 输出窗口 |
| 6 | char str[200],str2[200],temp[20]; | (第二次执行) |
| 7 | int i=0,j=0,count=0; | 输入字符串： |
| 8 | printf("Enter a string\n"); | 不要试图成为一个成功的人，而要试图成为一个有价值的人 |
| 9 | gets(str); | 输入要搜索的字符串： civil society |
| 10 | printf("Enter the string to be searched\n"); | 字符串 'civil society' 不存在于给定字符串中 |
| 11 | gets(str2); | |
| 12 | while(str2[i]!='\0') | |
| 13 | { | |
| 14 | k=0; | |
| 15 | while(str2[k]!='\0') | |
| 16 | { | |
| 17 | if(str[i]==str[k]) | |
| 18 | j++; k++; | |
| 19 | else | |
| 20 | { | |
| 21 | j=i+1; | |
| 22 | break; | |
| 23 | } | |
| 24 | if(str[k]=='\0') | |
| 25 | count++; | |
| 26 | } | |
| 27 | if(str[k]=='\0') | |
| 28 | i=j; | |
| 29 | else | |
| 30 | i++; | |
| 31 | } | |
| 32 | if(count==0) | |
| 33 | printf("String \"%s\" does not exist in the given string.\n", str2); | |
| 34 | else | |
| 35 | printf("String \"%s\" exists %d times\n",str2,count); | |
| 36 | } | |

## Program 11 | 一个班级由若干学生组成，他们的姓名以随机顺序输入。显示所有以特定字符开头的学生姓名

| 行 | PE 6-11.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Displaying the names of students starting with a particular character | 班级中有多少名学生：10 |
| 2 | #include<stdio.h> | 输入学生姓名： |
| 3 | #include<string.h> | Abhay Singh |
| 4 | main() | Neha Singh |
| 5 | { | Jasraj Singh |
| 6 | char names[40][30],firstchar; | Aditya Raina |
| 7 | int num,i; | Tarun Kumar |
| 8 | printf("How many students are there in the class:\n"); | Amol Sood |
| 9 | scanf("%d",&num); | Joydeep Chandra |
| 10 | printf("Enter the names of students:\n"); | Tushar Sharma |
| 11 | for(i=0;i<num;i++) | Rajni Bansal |
| 12 | gets(names[i]); | Sam |
| 13 | printf("\nEnter the first character of student's name:\n"); | 输入学生姓名的首字符： A |
| 14 | scanf("%c",&firstchar); | 姓名以 A 开头的学生有： |
| 15 | printf("\nStudents whose names starts with %c are:\n",firstchar); | Abhay Singh |
| 16 | for(i=0;i<num;i++) | Aditya Raina |
| 17 | if(names[i][0]==firstchar) | Amol Sood |
| 18 | puts(names[i]); | |
| 19 | } | |

## Program 12 | 一个班级由若干学生组成，他们的姓名以随机顺序输入。按排序顺序显示姓名

| 行 | PE 6-12.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Displaying the names of students in a sorted order | 班级中有多少名学生：10 |
| 2 | #include<stdio.h> | 输入学生姓名： |
| 3 | #include<string.h> | Neha Singh |
| 4 | #include<conio.h> | Jasraj Singh |
| 5 | main() | Aditya Raina |
| 6 | { | Tarun Kumar |
| 7 | char names[40][30], current[30]; | Amar Sood |
| 8 | int num, i,j; | Jaydeep Chandra |
| 9 | printf("How many students are there in the class:\t"); | Tushar Sharma |
| 10 | scanf("%d",&num); | Rajan Bansal |
| 11 | printf("\nEnter the names of students.\n"); | Sam |
| 12 | for(i=0;i<num;i++) | 排序后，学生姓名如下： |
| 13 | gets(names[i]); | Abhay Singh |
| 14 | for(i=0;i<num-1;i++) //Insertion Sort | Aditya Raina |
| 15 | { if(strcmp(names[i],names[i+1])>0) //equivalent to if(names[i]>names[i+1]) | Amar Sood |
| 16 | strcpy(current,names[i]); //equivalent to current=names[i] | Jasraj Singh |
| 17 | for(j=i-1;j>=0;j--) | Jaydeep Chandra |
| 18 | { | Neha Singh |
| 19 | strcpy(names[j+1],names[j]); //equivalent to names[j+1]=names[j] | Rajan Bansal |
| 20 | if(j==0||strcmp(names[j-1],current)<=0) | Sam |
| 21 | break; | Tarun Kumar |
| 22 | } | Tushar Sharma |
| 23 | } | |
| 24 | strcpy(names[j+1],current); | |
| 25 | } | |
| 26 | printf("\nAfter sorting, names of students are.\n"); | |
| 27 | for(i=0;i<num;i++) //Print sorted list | |
| 28 | puts(names[i]); | |
| 29 | } | |

## Program 13 | 昌迪加尔住房委员会已发布初步抽签中成功申请者的名单。查找给定姓名是否在名单中

| 行 | PE 6-13.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Searching a name in the list | 抽签名单中有多少名申请者？10 |
| 2 | #include<stdio.h> | 输入姓名： |
| 3 | #include<string.h> | Abhay Singh |
| 4 | main() | Neha Singh |
| 5 | { | Jasraj Singh |
| 6 | char applicants[40][30], name[30]; | Aditya Raina |
| 7 | int num, i,found=0; | Tarun Kumar |
| 8 | | Sam |
| 9 | scanf("%d",&num); | Amol Sood |
| 10 | printf("Enter the names :\n"); | Joydeep Chandra |
| 11 | for(i=0;i<num;++i) | Tushar Sharma |
| 12 | gets(applicants[i]); | Rajni Bansal |
| 13 | printf("\nEnter name to be searched:\t"); | |
| 14 | gets(name); | 输入要搜索的姓名： Sam |
| 15 | for(i=0;i<num;++i) // Linear search | 姓名 "Sam" 出现在成功申请者名单中 |
| 16 | if(strcmp(applicants[i],name)==0) | |
| 17 | found=1; | |
| 18 | if(found==1) | |
| 19 | printf("\n Name \"%s\" appears in the list of successful applicants"); | |
| 20 | else | |
| 21 | printf("\n Name \"%s\" does not appear in the list of successful applicants"); | |
| 22 | } | |

## Program 14 | 统计给定段落中的句子数、单词数和字符数

| 行 | PE 6-14.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Counting the number of sentences, words and characters in a given paragraph | 输入文本： |
| 2 | #include<stdio.h> | 你好！你好吗？你在哪里？我一直在寻找 |
| 3 | #include | 这些天来。 |
| 4 | { | |
| 5 | char paragraph[1000]; | 段落中的句子数为 4 |
| 6 | int i=0,sentence=0,word=0,chs=0; | 段落中的单词数为 15 |
| 7 | printf("Enter the text:\n"); | 段落中的字符数为 75 |
| 8 | scanf("%[^\n]",paragraph); | |
| 9 | while(paragraph[i]!='\0') | |
| 10 | { | |
| 11 | switch(paragraph[i]) | |
| 12 | { | |
| 13 | case '.': | |
| 14 | case '!': | |
| 15 | case '?': | |
| 16 | sentence++; | |
| 17 | chs++; | |
| 18 | break; | |
| 19 | case ' ': | |
| 20 | word++; | |
| 21 | chs++; | |
| 22 | break; | |
| 23 | default: | |
| 24 | chs++; | |
| 25 | } | |
| 26 | i++; | |
| 27 | } | |
| 28 | } | |
| 29 | printf("\nNumber of sentences in paragraph are %d\n",sentence); | |
| 30 | printf("Number of words in paragraph are %d\n",word+1); | |
| 31 | printf("Number of characters in paragraph are %d\n",chs); | |
| 32 | } | |

