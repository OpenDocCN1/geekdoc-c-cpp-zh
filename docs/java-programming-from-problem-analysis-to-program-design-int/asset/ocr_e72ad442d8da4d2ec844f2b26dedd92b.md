33. What is printed by the following program? Suppose the input is:

Miller
34
340

```
import java.util.*;
public class Exercise33
{
    static Scanner console = new Scanner(System.in);
    static final int PRIME_NUM = 11;
    public static void main(String[] arg)
    {
        final int SECRET = 17;
        String name;
        int id;
        int num;
        int mysteryNum;
        System.out.print("Enter last name: ");
        name = console.next();
        System.out.println();
        System.out.print("Enter a two digit number: ");
        num = console.nextInt();
        System.out.println();
        id = 100 * num + SECRET;
        System.out.print("Enter a positive integer less than 1000: ");
        num = console.nextInt();
        System.out.println();
        mysteryNum = num * PRIME_NUM - 3 * SECRET;
        System.out.println("Name: " + name);
        System.out.println("Id: " + id);
        System.out.println("Mystery number: " + mysteryNum);
    }
}
```

34. Rewrite the following program so that it is formatted properly.

```
import java.util.*;
public class Exercise34
{ static Scanner console = new Scanner(System.in);
  static final double X = 13.45; static final int Y=34;
  static final char BLANK= ' ';
  public static void main(String[] arg)
```