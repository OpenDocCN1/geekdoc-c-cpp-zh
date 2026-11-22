![](bbox=[0.05, 0.1, 0.9, 0.5])

# Figure 2.14 Location of order details.

Another interesting aspect of this situation is that each information node maintains different attributes about the order to suit the type of work it is doing. Typically, these are additional attributes. Figure 2.15 illustrates this. Basic details of the order are created by E-shop and are sent to Shipping. Shipping does not change these attributes. Instead, it extends the information entry with new attributes to capture the shipping and warehouse details—resulting in a HYBRID USAGE information collection.

Invoicing also has a hybrid usage information collection for orders, but the additional attributes it has are related to payments.

In all cases, the way each information node manages the order details follows the INFORMATION ACTIVITY pattern. The information entry is created when work starts, it is updated while work is going on, and no further updates are made once work is completed. The complication is that the entire order-processing business transaction is spread across a number of information nodes and none of them have the complete picture. As a result, implementing Cancel Order is going to be a challenge.