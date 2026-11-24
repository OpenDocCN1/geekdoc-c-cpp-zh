| Name | Col1 | Col2 | Col3 | Col4 | Total |
|---|---|---|---|---|---|
| R.Daniel | 44 | 55 | 66 | 77 | 242 |
| S.Laxmi | 45 | 67 | 38 | 55 | 205 |
| S.Mani | 86 | 72 | 0 | 25 | 183 |

Fig. 11.14 Preparation of the rank list of a class of students

# 2. Inventory Updating

The price and quantity of items stocked in a store changes every day. They may either increase or decrease. The program in Fig. 11.15 reads the incremental values of price and quantity and computes the total value of the items in stock.

The program illustrates the use of structure pointers as function parameters. &item, the address of the structure item, is passed to the functions update() and mul(). The formal arguments product and stock, which receive the value of &item, are declared as pointers of type struct stores.

```
Program
struct stores
{
    char name[20];
    float price;
    int quantity;
};
main()
{
    void update(struct stores *, float, int);
    float mul(struct stores *);
    struct stores item = {"XYZ", 25.75, 12};
    struct stores *ptr = &item;
    printf("\nIncrement values:");
    scanf("%f %d", &p_increment, &q_increment);
    /* update(&item, p_increment, q_increment); */
    /* update(&item, p_increment, q_increment); */
    printf("\nUpdated values of item\n");
    printf("Name : %s\n", ptr->name);
    printf("Price : %f\n", ptr->price);
    printf("Quantity : %d\n", ptr->quantity);
    /* value = mul(&item); */
    /* value = mul(&item); */
```

```
printf("\nValue of the item = %f\n", value);
void update(struct stores *product, float p, int q)
{
    product->price += p;
    product->quantity += q;
}
float mul(struct stores *stock)
{
    return(stock->price * stock->quantity);
}
```

Output
Input increment values: price increment and quantity increment
10 12
Updated values of item
Name : XYZ
Price : 35.750000
Quantity : 24
Value of the item = 858.000000

Fig. 11.15 Use of structure pointers as function parameters

# Review Questions

# 11.1 State whether the following statements are true or false.

+   (a) Pointer constants are the addresses of memory locations.
+   (b) Pointer variables are the addresses of memory locations.
+   (c) The underlying type are declared using the address operator.
+   (d) Pointers to pointer type of a pointer variable is void.
+   (e) Pointers to pointers is a term used to describe pointers whose contents are the address of another pointer.
+   (f) It is possible to cast a pointer to float to a pointer to integer.
+   (g) An integer can be added to a pointer.
+   (h) A pointer can never be subtracted from another pointer.
+   (i) When an array is passed as an argument to a function, a pointer is passed.
+   (j) Pointers cannot be used as formal parameters in headers to function definitions.

# 11.2 Fill in the blanks in the following statements.

+   (a) A pointer variable contains as its value the ___ of another variable.
+   (b) The ___ operator is used with a pointer to de-reference the address contained in the pointer.