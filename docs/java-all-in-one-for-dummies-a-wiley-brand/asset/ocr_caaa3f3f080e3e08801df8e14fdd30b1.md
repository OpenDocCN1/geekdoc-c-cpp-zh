# Using Initializers

An initializer (sometimes called an *initializer block*) is a lonely block of code that's placed outside any method, constructor, or other block of code. Initializers are executed whenever an instance of a class is created, regardless of which constructor is used to create the instance.

Initializer blocks are similar to variable initializers used to initialize variables. The difference is that with an initializer block, you can code more than one statement. Here's a class that gets the value for a class field from the user when the class is initialized:

```
```java
class PrimeClass
{
   private Scanner sc = new Scanner(System.in);

   public int x;

   {
      System.out.print(
         "Enter the starting value for x: ");
      x = sc.nextInt();
   }
}
```
```

![](bbox=[0.15, 0.54, 0.25, 0.62])

You can almost always achieve the same effect by using other coding techniques, which usually are more direct. You could prompt the user for the value in the constructor, for example, or you could call a method in the field initializer, like this:

```
```java
class PrimeClass
{
   private Scanner sc = new Scanner(System.in);

   public int x = getX();

   private int getX()
   {
      System.out.print("Enter the starting value "
         + "for x: ");
      return sc.nextInt();
   }
}
```
```