**Q3. Which of the following forms of inheritance are suppored in Java?**
A. Single B. Multiple
C. Hierarchical D. Multilevel

**Ans.** Options A, C and D are correct.

**Q4. Which of the following members can be inherited?**
A. public B. protected
C. Only A D. Only B
E. Both A and B F. None of the above

**Ans.** Option E is correct.

**Q5. A private member:**
A. Can be inherited B. Cannot be inherited
C. Can't say

**Ans.** Option B is correct.

**Q6. Consider the following program:**

```java
class s
{
public void display()
{
System.out.println ("Hello from Super class");
}
}
class Sb extends s
{
public static void main(String s[])
{
Sb obj = new Sb();
obj.display();
}
}
```

**What is the result when the preceding program is compiled and executed?**
A. The program will not compile
B. The program will compile but not execute
C. The program will execute successfully and print Hello from Super class
D. None of the above

**Ans.** Option C is correct.

# ## Short Answer Questions

**Q1. What do you mean by OOP?**
**Ans.** OOP is a technique that allows you to implement that famous programming dictum: divide and conquer . The idea behind OOP is to encapsulate private data and methods into objects, thereby making each object semiautonomous, and enclose the data and methods in a way that prevents them from cluttering the general namespace.