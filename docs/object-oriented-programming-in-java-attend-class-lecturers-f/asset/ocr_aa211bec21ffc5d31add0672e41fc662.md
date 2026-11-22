[Note: here in this package, already there are some classes-which we made earlier.]

# Implementation:

Now let us go through an example. Consider two travel companies-a and b. Company a conducts tours for Goa and Kerala. Company b conducts tours for Goa and Andaman. Any tourist can seek information from them for any particular tour package.

Here we have covered both of the following scenarios:

+   1. Less challenging situation:

Only Company a conducts tour for Kerala and Only company b conducts tour for Andaman.

+   2. More Challenging situation:

Notice that both of the companies are providing tour for Goa. And we need to get the information through the GoaPackage Class. [See both the packages are using the same class name]

# Eclipse Package Explorer View:

```
tour.company
a
GoaPackage.java
KeralaPackage.java
b
AndamanPackage.java
GoaPackage.java
```

```
// GoaPackage.java [For Company A, in tour.company.a package]
package tour.company.a;
public class GoaPackage
{
int basic_price=10000;
public void ShowPrice()
{
System.out.println("***Tariff for Goa tour in Company A***" );
System.out.println("For two person , Goa tour package is Rs. "+ basic_price*2
System.out.println("For four person , Goa tour package is Rs. "+
```