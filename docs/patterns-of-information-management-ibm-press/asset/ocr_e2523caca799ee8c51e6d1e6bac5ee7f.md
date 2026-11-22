# Understanding the Status of Orders

With the Customer Hub in place, the Customer-Care application can review and update all customers' information, and any changes will be propagated to the other information nodes.

MCHS Trading's next project is to focus on the status of customer orders. When customers log in to E-Shop or telephone the call center, they should be able to find out the status of any outstanding order and make changes to it.

Customer-Care is implemented using AGILE BUSINESS PROCESSES. Figure 2.13 shows an example of the Cancel Order process MCHS Trading would like to implement.

![](bbox=[0.102, 0.322, 0.848, 0.471])

Figure 2.13 Cancel Order agile business process.

With the current solution, orders flow from their order-taking application (E-Shop, Mail-Shop, and Stores) to Shipping and then on to Invoicing. See Figure 2.14. Orders are stored in all of these systems, but it is only the system that is currently working on an order that has the current state. For example,

+   - If an order has just been made through the E-Shop, it only appears in the E-Shop's order information collection.
+   - A little later, when Shipping is processing the order, the original order will still be stored in E-Shop, plus an updated copy in Shipping that contains information about the state of the delivery.
+   - Finally, when the order is delivered, a new copy of the order is added to Invoicing's order information collection to cover the payment and accounting details. The E-Shop still has the original order, and Shipping knows what happened up to the point where all of the goods were delivered, but neither application has the final state of the order.