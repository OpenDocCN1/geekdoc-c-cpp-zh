
## Part of a ProductList class that overloads the + operator

```csharp
public class ProductList
{
    private List<Product> products;

    public void Add(Product p)
    {
        products.Add(p);
    }

    public static ProductList operator + (ProductList pl, Product p)
    {
        pl.Add(p);
        return pl;
    }
    .
    .
}
```

### Code that uses the + operator of the ProductList class

```csharp
ProductList products = new ProductList();
Product p = new Product("CS15", "Murach's C# 2015", 56.50m);
products = products + p;
```

### Another way to use the + operator

```csharp
products += p;
```

### Code that uses an expression-bodied operator

```csharp
public ProductList Add(Product p)
{
    products.Add(p);
    return this;
}

public static ProductList operator + (ProductList pl, Product p) =>
    pl.Add(p);
```

### Description

- You can overload the built-in arithmetic operators so they perform customized functions on objects created from the class that defines them.
- You should overload only those arithmetic operators that make sense for a class. For example, it’s reasonable to overload the + operator for the ProductList class as a way to add products to a product list. But it doesn’t make sense to overload the * or / operators for this class.
- You don’t overload the += or -= operators separately. Instead, these operators are handled automatically by the overloaded + and – operators.
- An operator that simply returns an expression or executes a single statement can be coded as an expression-bodied operator.

## How to overload relational operators

Figure 13-10 shows that relational operators are often more difficult to overload than arithmetic operators. Here, the first example shows how to implement the == operator for the Product class so you can compare products based on their values rather than on object references. The two objects that will be compared are passed as arguments to this operator.

The operator starts by using the Equals method of the Object class to check both objects to see if they're equal to null. This implementation of the Equals method is based on reference, not value. As a result, it lets you test an object to see if it is null. This testing is necessary to prevent the overloaded == operator from throwing an exception if one of the operands is null.

If both operands are null, the == operator returns true. If the first operand is null but the second one isn't, it returns false. And if the first operand isn't null, the == operator calls the Equals method of the first operand to compare it with the second operand, and then returns the result of the comparison.

Notice that the declaration for the Equals method includes the override keyword. That means that it overrides the Equals method defined by the Object class that every class inherits. In the next chapter, you'll learn how to work with inheritance. Then, you'll be able to understand how this code works.

The Equals method starts by testing the object that's passed to it, in this case, the second operand of the == operator, for a null. If this object is null, the Equals method returns false. That makes sense, because no object should be considered equal to a null.

If the object that's passed to the Equals method isn't null, this method casts the object to a Product object named p. Then, it compares its own Code, Description, and Price values with the Code, Description, and Price values of the p object. If all three properties are equal, it returns true. Otherwise, it returns false.

When you overload a comparison operator, you must also overload the operator that performs the opposite operation. If, for example, you overload the == operator, you must also overload the != operator. Similarly, if you overload the < operator, you must also overload the > operator. The code that's used to implement the != operator in the Product class is also shown in this figure. As you can see, this operator defines itself in terms of the == operator. That way, you can be sure that these operators return consistent results.

The last method that's required when you overload the == operator is the GetHashCode method. Like the Equals method, this method overrides the GetHashCode method that's defined by the Object class. The main requirement for the GetHashCode method is that it must always return the same value for any two objects that are considered equal by the Equals method. The easiest way to accomplish that is to combine the values that are used for comparison in the Equals method to create a string, and then return the hash code of that string.

The second example in this figure shows how you can use the == operator to compare two Product objects. First, two object variables named p1 and p2 are created from the Product class with identical values. Then, the products are

### Code that overloads the == operator for a Product class

```csharp
public static bool operator == (Product p1, Product p2)
{
    if (Object.Equals(p1, null))
        if (Object.Equals(p2, null))
            return true;
        else
            return false;
    else
        return p1.Equals(p2);
}

public static bool operator != (Product p1, Product p2)
{
    return !(p1 == p2);
}

public override bool Equals(Object obj)
{
    if (obj == null)
        return false;

    Product p = (Product)obj;
    if (this.Code == p.Code &&
        this.Description == p.Description &&
        this.Price == p.Price)
        return true;
    else
        return false;
}

public override int GetHashCode()
{
    string hashString = this.Code + this.Description + this.Price;
    return hashString.GetHashCode();
}
```

### Code that uses the == operator of the Product class

```csharp
Product p1 = new Product("CS15", "Murach's C# 2015", 56.50m);
Product p2 = new Product("CS15", "Murach's C# 2015", 56.50m);
if (p1 == p2)       // This evaluates to true. Without the overloaded
    // == operator, it would evaluate to false.
```

### Description

- If you overload the == operator, you must also override the non-static Equals method. Then, the == operator should use this Equals method for its equality test.
- Before it calls the Equals method, the overloaded == operator should test the operands for null values. If both operands are null, they should be considered equal. If only the first operand is null, the operands should be considered unequal.
- Relational operators must always be implemented in pairs. For example, if you overload the == operator, you must also overload the != operator.
- When you override the Equals method, you must also override the GetHashCode method. That’s because the GetHashCode method must return the same hash code for any two instances that are considered equal by the Equals method.

compared in an if statement using the == operator. Because both products have the same Code, Description, and Price values, this comparison returns true. If the Product class didn't override the == operator, however, this comparison would return false because the p1 and p2 variables refer to different instances of the Product class, even though they both have the same values.

Before I go on, you might want to consider why it's necessary for the == operator to be static. If it weren't, you would have to call it from an instance of the Product class, for example, p1. But what if p1 was null? In other words, what if p1 didn't refer to an instance of the Product class? In that case, you couldn't use the == operator. To work with null operands, then, overloaded operators must be declared as static.

## An enhanced version of the Product Maintenance application

Now that you've learned the techniques for enhancing your classes, the topics that follow present an enhanced version of the Product Maintenance application that uses those enhancements. From the user's standpoint, this application operates exactly like the one that was presented in chapter 12. The only difference is that the classes in this version of the application are implemented differently. Specifically, the ProductList class includes the additional members that are shown in figure 13-2.

Because the code for the Product class is the same as the Product class presented in chapter 12, I won't repeat it here. Similarly, the New Product form that's used in this version of the Product Maintenance application is identical to the code shown in chapter 12. As a result, I won't repeat that code either. Finally, like the application in chapter 12, you should know that this application will work with any of the three versions of the ProductDB class that are presented in chapters 21 and 22.

### The code for the ProductList class

Figure 13-11 shows the code for the ProductList class, which stores a collection of Product objects. To help you follow it, I've highlighted some of the critical statements.

As you can see, this class begins by declaring a List<> object named products. This instance variable is used to store the product list. Next, the ProductList class declares a delegate named ChangeHandler and an event named Changed that uses this delegate. This event is raised whenever the contents of the products list are changed.

The two indexers for this class let users of the class access a specific product in the list by specifying an integer value or a product code. Since these indexers are similar to the two indexers in figure 13-3, you shouldn't have any trouble understanding how they work. The main difference is that the set accessor for the first indexer raises the Changed event to indicate that the contents of the products list have been changed.
