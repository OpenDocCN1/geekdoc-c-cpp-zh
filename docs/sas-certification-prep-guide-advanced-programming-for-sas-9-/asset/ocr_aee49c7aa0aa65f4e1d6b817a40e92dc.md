# Example: Composite Index That Can Be Used to Optimize Multiple Conditions

Suppose your program contains a WHERE statement that has two conditions, and suppose that each condition references one of the first two key variables in a composite index:

| WHERE Statement | Available index |
|---|---|
| where order_date='01jan2000'd and delivery_date='02jul2000'd; | composite index defined on the following variables: Order_Date (first key variable) Delivery_Date (second key variable) Product_ID (third key variable) |

Because the two variables that are referenced in the WHERE expression are the first two key variables in the composite index, SAS can use the composite index for compound optimization if the WHERE conditions meet all other requirements for optimization.

# Example: Composite Index That Can Be Used to Optimize One Condition

The following WHERE statement also contains two conditions, and each condition references one of the variables in the composite index:

| WHERE Statement | Available index |
|---|---|
| where order_date='01jan2000'd and product_id='220101400106'; | composite index defined on the following variables: Order_Date (first key variable) Delivery_Date (second key variable) Product_ID (third key variable) |

As in the previous WHERE statement, Order_Date is the first key variable in the index. However, in this situation, the composite index can be used to optimize only the first condition. The second condition references the third key variable, Product_ID, but the WHERE expression does not reference the second key variable, Delivery_Date. Without a reference to both the first and second key variables, compound optimization cannot occur.

# Example: Composite Index That Cannot Be Used for Optimizing

Now suppose your program contains a WHERE statement that references only the second and third key variables in the composite index, as shown below: