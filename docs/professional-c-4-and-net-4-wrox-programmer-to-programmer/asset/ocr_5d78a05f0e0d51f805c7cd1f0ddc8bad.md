```
Address of x is 0x12F480, size is 4, value is 10
Address of y is 0x12F484, size is 2, value is -1
Address of z is 0x12F486, size is 1, value is 4
Address of w is 0x12F488, size is 8, value is 1.5
Address of px=ax is 0x12F49C, size is 4, value is 0x12F480
Address of py=ay is 0x12F498, size is 4, value is 0x12F48C
Address of pz=az is 0x12F494, size is 4, value is 0x12F4A0
Returning 'pki, x = 20
*pX = 20
x treated as a double = 2.8696512997082E-308
```

Checking through these results confirms the description of how the stack operates presented in the “Memory Management Under the Hood” section earlier in this chapter. It allocates successive variables moving downward in memory. Notice how it also confirms that blocks of memory on the stack are always allocated in multiples of 4 bytes. For example, y is a short (of size 2), and has the (decimal) address 1242248, indicating that the memory locations reserved for it are locations 1242248 through 1242287. If the .NET runtime had been strictly packing up variables next to each other, y would have occupied just two locations, 1242284 and 1242285.

The next example illustrates pointer arithmetic, as well as pointers to structs and class members. This example is named PointerPlayground2. To start, you define a struct named CurrencyStruct, which represents a currency value as dollars and cents. You also define an equivalent class named CurrencyClass:

```
internal struct CurrencyStruct
{
    public long Dollars;
    public byte Cents;

    public override string ToString()
    {
        return "$" + Dollars + "." + Cents;
    }
}
```

```
internal class CurrencyClass
{
    public long Dollars;
    public byte Cents;

    public override string ToString()
    {
        return "$" + Dollars + "." + Cents;
    }
}
```

code download PointerPlayground.sn

Now that you have your struct and class defined, you can apply some pointers to them. Following is the code for the new example. Because the code is fairly long, we will go through it in detail. You start by displaying the size of CurrencyStruct, creating a couple of CurrencyStruct instances and creating some CurrencyStruct pointers. You use the `pamount` pointer to initialize the members of the `amount1` CurrencyStruct and then display the addresses of your variables:

```
public static unsafe void Main()
{
    Console.WriteLine(
        $"Size of CurrencyStruct struct is " + sizeof(CurrencyStruct));
    CurrencyStruct amount1, amount2;
    CurrencyStruct* pamount = &amount1;
    long* pdollars = (long*)pamount->Dollars;
    byte* pcents = (byte*)pamount->Cents;
```