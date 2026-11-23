```
12. 	if(*b=='\0')
13. 		return 1;
14. 	int value=(*a-*b);
15. 	return value;
16. }
```

# ## Substring function

Write a C function that will copy first n character from a source string to the destination string.

# ## Example 14.23:

```
1. char* mySubstr(char* src, char* dst, int n)
2. {
3. 	int count=n;
4. 	char* ptr=dst;
5. 	do
6. 	{
7. 		n--;
8. 		if(n==0)
9. 		{
10. 			ptr[count-1]='\0';
11. 			break;
12. 		}
13. 		else
14. 		{
15. 			dst++=src++;
16. 		}
17. 	} while(src);
18. 	return ptr;
19. }
```

# ## String duplicate function

Write a C function that will return a pointer to a new string that is a duplicate of the input string. Memory for the new string is obtained with malloc and