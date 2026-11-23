```
7.             return 0;
8.         }
9.         if(root==NULL)
10.         {
11.             cout <<"node found"<<endl;
12.             return 0;
13.         }
14.         while(root->child[*str - 'a']&&& *(str+1)!='\0' &&& root->child[*str - 'a']->ch == *str )
15.         {
16.             root=root->child[*str - 'a'];
17.             str++;
18.         }
19.         //char does not match or char index child does not exist
20.         if( !root->child[*str - 'a'] ||| root->child[*str - 'a']->ch != *str)
21.         {
22.             cout <<"node not found"<<endl;
23.             return 0;
24.         }
25.         if( *(str+1)=='\0')
26.         {
27.             if(root->child[*str - 'a']->ch == *str &&& root->child[*str - 'a']->flag==1)
28.         {
29.             cout <<"node found"<<endl;
30.             return 1;
31.         }
32.         }
33.         cout <<"node not found"<<endl;
34.             return 0;
35.     }
```

```
1. int main()
2. {
3.     triePtr root=NULL;
4.     char a[]="hemant";
```