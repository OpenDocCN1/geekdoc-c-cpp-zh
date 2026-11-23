```
public static unsafe void Main()
{
    Console.WriteLine(
        "Size of CurrencyStruct struct is " + sizeof(CurrencyStruct));
    CurrencyStruct amount1, amount2;
    CurrencyStruct* pAmount = &amount1;
    long* pDollars = (long*)pAmount->Dollars;
    byte* pCents = (byte*)pAmount->Cents;

    Console.WriteLine("Address of amount1 is 0x{0:X}, {1}(&amount1);
    Console.WriteLine("Address of amount2 is 0x{0:X}, {1}(&amount2);
    Console.WriteLine("Address of pAmount is 0x{0:X}, {1}(&pAmount);
    Console.WriteLine("Address of pDollars is 0x{0:X}, {1}(&pDollars);
    Console.WriteLine("Address of pCents is 0x{0:X}, {1}(&pCents);
    pAmount->Dollars = 20;
    *pCents = 50;
    Console.WriteLine("amount1 contains " + amount1);
}
```

Now you do some pointer manipulation that relies on your knowledge of how the stack works. Due to the order in which the variables were declared, you know that amount2 will be stored at an address immediately below amount1. The sizeof(CurrencyStruct) operator returns 16 (as demonstrated in the screen output coming up), so CurrencyStruct occupies a multiple of 4 bytes. Therefore, after you decrement your currency pointer, it points to amount2:

```
--pAmount; // this should get it to point to amount2
Console.WriteLine("amount2 should have address 0x{0:X} and contains {1}",
    (uint)pAmount, *pAmount);
```

Notice that when you call Console.WriteLine, you display the contents of amount2, but you haven’t yet initialized it. What is displayed will be random garbage—whatever happened to be stored at that location in memory before execution of the example. There is an important point here: Normally, the C# compiler would prevent you from using an uninitialized variable, but when you start using pointers, it is very easy to circumvent many of the usual compilation checks. In this case, you have done so because the compiler has no way of knowing that you are actually displaying the contents of amount2. Only you know that, because your knowledge of the stack means that you can tell what the effect of decrementing pAmount will be. Once you start doing pointer arithmetic, you will find that you can access all sorts of variables and memory addresses that the compiler would usually stop you from accessing, hence the description of pointer arithmetic as unsafe.

Next, you do some pointer arithmetic on your pCents pointer. pCents currently points to amount1.Cents, but the aim here is to get it to point to amount2.Cents, again using pointer operations instead of directly telling the compiler that’s what you want to do. To do this, you need to decrement the address pCents contains by sizeof(Currency):

```
// do some clever casting to get pCents to point to cents
// inside amount2
CurrencyStruct* pTempCurrency = (CurrencyStruct*)pCents;
pTempCurrency--; // pTempCurrency ;
Console.WriteLine("Address of pCents is now 0x{0:X}", (uint*)pCents);
```

Finally, you use the fixed keyword to create some pointers that point to the fields in a class instance and use these pointers to set the value of this instance. Notice that this is also the first time that you have been able to look at the address of an item stored on the heap, rather than the stack:

```
Console.WriteLine("\nNow with classes");
// now try it out with classes
CurrencyClass amount3 = new CurrencyClass();
```