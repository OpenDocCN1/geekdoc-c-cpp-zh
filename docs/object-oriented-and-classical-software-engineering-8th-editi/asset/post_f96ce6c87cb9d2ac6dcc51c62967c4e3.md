
produced specifications in which Meyer detected 12 faults, what chance does an ordinary computer professional working under time pressure have of producing a fault-free specification document? Worse still, the text-processing problem can be coded in 25 or 30 lines, whereas real-world products can consist of hundreds of thousands or even millions of lines of source code.

Clearly, natural language is not a good way of specifying a product. In this chapter, better alternatives are described. The order in which the analysis techniques are presented is from the informal to the more formal.

## 12.3 Structured Systems Analysis

The use of graphics to specify software was an important technique of the 1970s. Three techniques using graphics became particularly popular: those of DeMarco [1978], Gane and Sarson [1979], and Yourdon and Constantine [1979]. All three techniques are equally good and essentially equivalent. Gane and Sarson's approach is presented here because their notation, currently, probably is the most widely used in the industry. As an aid to understanding the technique, consider the following mini case study.

![](img/9419ba816871e73387125a555808e12e_384_0.png)

### 12.3.1 Sally's Software Shop Mini Case Study

Sally's Software Shop buys software from various suppliers and sells it to the public. Sally stocks popular software packages and orders others as required. Sally extends credit to institutions, corporations, and some individuals. Sally's Software Shop is doing well, with a monthly turnover of 300 packages at an average retail cost of $250 each. Despite her business success, Sally has been advised to computerize. Should she?

The question, as stated, is inadequate. It should read: Which, if any, business functions—accounts payable, accounts receivable, and inventory—should be computerized? Even this is not enough—is the system to be batch or online? Is there to be an in-house computer or is outsourcing to be used? But, even if the question is refined further, it still misses the foundational issue: What is Sally's objective in computerizing her business?

Only when Sally's objectives are known can the analysis continue. For example, if she wishes to computerize simply because she sells software, then she needs an in-house system with a variety of sound and light effects that ostentatiously shows off the possibilities of a computer. On the other hand, if she uses her business to launder "hot" money, then she needs a product that keeps four or five different sets of books and leaves no audit trail.

This example assumes that Sally wishes to computerize "to make more money." This does not help very much, but it is clear that cost-benefit analysis can determine whether to computerize each (or any) of the three sections of her business. The main danger of many standard approaches is that one is tempted to come up with the solution first, for example, a Lime III computer with a 50-gigabyte hard disk and a laser printer, and find out what the problem is later. In contrast, Gane and Sarson [1979] use structured systems analysis, a nine-step technique, to analyze the client's needs. An important point is that stepwise refinement is used in many of those nine steps; this will be indicated as the technique is demonstrated.

**FIGURE 12.1** The symbols of Gane and Sarson's structured systems analysis.

![](img/9419ba816871e73387125a555808e12e_385_0.png)

Having determined Sally's requirements, the first step in the structured systems analysis is to determine the logical data flow, as opposed to the physical data flow (that is, what happens, as opposed to how it happens). This is done by drawing a data flow diagram (DFD). The DFD uses the four basic symbols shown in Figure 12.1. (Gane and Sarson's notation is similar, but not identical, to that of DeMarco [1978] and Yourdon and Constantine [1979].)

### Step 1. Draw the DFD

The DFD for any nontrivial product is likely to be large. The DFD is a pictorial representation of all aspects of the logical data flow and, as such, is guaranteed to contain considerably more than 7 ± 2 elements. For this reason, the DFD must be developed by stepwise refinement (Section 5.1).

A data flow diagram is constructed by identifying the data flows within the requirements document or rapid prototype. Each flow of data starts and ends either at a source or destination of data (represented by a double-square box) or at a data store (represented by an open-ended rectangle). The data are transformed by one or more processes (represented by a rounded rectangle). At each successive refinement, either a new flow of data is added to the DFD or an existing flow of data is refined by the addition of further details.

Returning to the example, the first refinement is shown in Figure 12.2. This diagram of logical data flow can have many interpretations. Two possible implementations follow:

In Implementation 1, data store PACKAGE_DATA consists of some 900 shrink-wrapped boxes containing diskettes or CDs displayed on shelves, as well as a number of catalogs in a desk drawer. Data store CUSTOMER_DATA is a collection of 5 x 7 inch cards held together by a rubber band, plus a list of customers whose payments are overdue. Process (action) process_orders is Sally looking for the appropriate package on the shelves, if necessary looking it up in a catalog, and then finding the correct 5 x 7 card and checking that the customer's name is not on the list of defaulters. This implementation is totally manual and corresponds to the way Sally currently conducts her business.

**FIGURE 12.2** The data flow diagram for Sally's Software Shop: first refinement.

![](img/9419ba816871e73387125a555808e12e_386_0.png)

In Implementation 2, data stores PACKAGE_DATA and CUSTOMER_DATA are computer files and process_orders is Sally entering the customer's name and the name of the package at a terminal. This implementation corresponds to a fully computerized solution with all information available online.

The DFD of Figure 12.2 represents not only the preceding two implementations but also an infinity of other possibilities. The key point is that the DFD represents a flow of information—the actual package that Sally's customer wants is not important to the flow.

The DFD is now refined stepwise. The second refinement is depicted in Figure 12.3. The logical flow of data representing what happens when the customer requests a package Sally does not have on hand is added to the DFD. Specifically, details of that package are placed in the data store PENDING_ORDERS, which might be a computer file, but at this stage equally well could be a manila folder. Data store PENDING_ORDERS is scanned daily, by the computer or Sally; and if there are sufficient orders for one supplier, then a batched order is placed. Also, if an order has been waiting for 5 working days, it is ordered, regardless of how many packages are waiting to be ordered from the relevant supplier. This DFD does not show the logical flow of data when the software package arrives from the supplier nor does it show financial functions such as accounts payable and accounts receivable. These will be added in the third refinement.

Only a portion of the third refinement is shown in Figure 12.4, because the DFD is starting to become large. In this refinement, the logical flow of data relating to accounts receivable is added to the DFD.

The rest of the DFD relates to accounts payable and to the software suppliers. The final DFD will be larger still, stretching over perhaps six pages. But it will be understood easily by Sally, who will sign off on it, confirming that it is an accurate representation of the logical flow of data in her business. For a larger product, the DFD is larger. After a certain point it becomes impractical to have just one DFD, and a hierarchy of DFDs is needed. A single box at one level is expanded into a complete DFD at a lower level.

**FIGURE 12.3** The data flow diagram for Sally's Software Shop: second refinement.

![](img/9419ba816871e73387125a555808e12e_387_0.png)

In this section, we outline the construction of the DFD for Sally's Software Shop. A more detailed example of the construction of a data flow diagram is given in Section 12.4.

### Step 2. Decide What Sections to Computerize and How (Batch or Online)

The choice of what to automate often depends on how much the client is prepared to spend. Obviously, it would be nice to automate the entire operation, but the cost of this may be prohibitive. To determine which sections to automate, cost-benefit analysis is applied to the various possible strategies for computerizing each section. For example, for each section of the DFD, a decision has to be made as to whether that group of operations should be performed in batch or online. With large volumes to process and tight controls required, batch processing is often the answer; but with small volumes and an in-house computer, online processing appears to be better. Returning to the example, one alternative is to automate accounts payable in batch and validate orders online. A second alternative is to automate everything, with the editing of the software supplier consignment notes against orders being done online or batch, and the rest of the operations done online. A key point is that the DFD corresponds to all the preceding possibilities. This is consistent with not making a commitment as to how to solve the problem during the classical analysis phase but rather waiting until the design phase.

The next three stages of Gane and Sarson's technique are the stepwise refinement of the flows of data (arrows), processes (rounded rectangles), and data stores (open rectangles).
