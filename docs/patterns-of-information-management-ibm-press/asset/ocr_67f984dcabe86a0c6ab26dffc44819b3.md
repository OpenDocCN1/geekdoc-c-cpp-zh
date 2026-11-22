| System | Description |
| :--- | :--- |
| Order-Tracking | Order-Tracking is an INFORMATION ACTIVITY HUB that determines the status of orders as they flow between the order-processing applications. |
| Predictive Analytics | MCHS Trading introduces an INFORMATION NODE that facilitates an OPERATIONAL ANALYTICS solution. This includes a highly specialized set of analytics processes that are fed by multiple information supply chains. |
| Product Hub | Product Hub is a specialized application for managing product details, primarily by the Merchandising Department. It is the centralized master for product details and read-only copies of product details are sent to the other systems that need them. |
| Purchasing | Purchasing is an APPLICATION NODE that coordinates the acquisition of products to be sold from suppliers (as well as for MCHS Trading itself). It receives input from the Product Hub (among other sources) in the form of purchase order requests and creates purchase orders for suppliers. |
| Re-Stocking | Re-Stocking is an OPERATIONAL.STATUS STORE that helps provide information from the Shipping application to handle customer orders that are delayed waiting for new stock to arrive from the suppliers. |
| Reporting Hub | Reporting Hub is a HISTORICAL SYSTEM of RECORD solution for maintaining a complete picture of the enterprise. |
| Shipping | Shipping is an APPLICATION NODE that ensures goods are shipped to customers as part of order processing. It is working with the inventory systems in the three physical warehouses to determine the best place to ship the goods from. |
| Stores | Stores is an APPLICATION NODE that supports the physical stores (shops). When the stores are open, this application is running at full capacity, which is why it has the Stores-Mirror to provide access to its information. |
| Stores-Mirror | Stores-Mirror is an INFORMATION MIRROR STORE that replicates information from the Stores application. |
| Supplier-net | Supplier-net is an INFORMATION BROKER that is managing the exchanges of product details and orders for new stock to suppliers. |