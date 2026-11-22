
- 2. Print a listing of investments or mortgages:

To print a list of investments, the USER enters an investment_report_request. Process generate_listing_of_investments then obtains investment data from store INVESTMENT_DATA, formats the report, and then prints the report. Printing a listing of mortgages is similar.

- 3. Print a report showing available funds for mortgages for the week:

The USER enters a funds_availability_report_request. To determine how much money is available for mortgages for the current week, process compute_availability_of_funds_and_generate_funds_report obtains:

  - investment_details from store INVESTMENT_DATA and computes the expected total annual return on investments.
  - mortgage_details from store MORTGAGE_DATA and computes the expected income for the week, expected mortgage payments for the week, and expected grants for the week.
  - annual_operating_expenses from store EXPENSES_DATA and computes the expected annual operating expenses.

Process compute_availability_of_funds_and_generate_funds_report then uses these results to compute available_funds_for_week, formats the report, and then prints the report.

The remainder of the structured systems analysis appears in Appendix D. The organization and presentation of the material in Appendix D is such that the client can rapidly understand exactly what is going to be built.

## 12.5 Other Semiformal Techniques

Gane and Sarsen's technique clearly is more formal than writing a specification document in a natural language. At the same time, it is less formal than many of the techniques presented in the following discussion, such as Petri nets (Section 12.8) and Z (Section 12.9). Dart and her coworkers classify analysis and design techniques as informal, semiformal, or formal [Dart, Ellison, Feller, and Habermann, 1987]. In terms of this classification, Gane and Sarsen's structured systems analysis is a semiformal specification technique, whereas the other two techniques mentioned in this paragraph are formal techniques.

Structured systems analysis is used widely; there is a good chance you may be employed by an organization that uses structured systems analysis or some variant of it. However, there are many other good semiformal techniques; see, for example, the proceedings of the various international workshops on software specification and design. Because of space limitations, all that will be given here is a brief description of a few well-known techniques.

PSL/PSA [Teichrow and Hershey, 1977] is a computer-aided technique for specifying information-processing products. The name comes from the two components of the technique: the problem statement language (PSL) used to describe the product and the problem statement analyzer (PSA) that enters the PSL description into a database and produces reports on request. PSL/PSA is still used, particularly for documenting products.

SADT [Ross, 1985] consists of two interrelated components, a box-and-arrow diagramming language termed structural analysis (SA) and a design technique (DT); hence, SADT. Stepwise refinement underlies SADT to a greater extent than with Gane and Sarsen's technique; a conscious effort has been made to adhere to Miller's Law. As Ross [1985] puts it, “Everything worth saying about anything worth saying something about, must be expressed in six or fewer pieces.” SADT has been used successfully in specifying a wide variety of products, especially complex, large-scale projects. Like many other similar semi-formal techniques, its applicability to real-time systems is less clear.

On the other hand, SREM (the software requirements engineering method, pronounced “shrem”) was designed explicitly for specifying the conditions under which certain actions are to occur [Alford, 1985]. For this reason, SREM has been particularly useful for specifying real-time systems and has been extended to distributed systems. SREM consists of a number of components. RSL is a specification language. REVS is a set of tools that perform a variety of specification-related tasks, such as translating the RSL specifications into an automated database, automatically checking for data flow consistency (ensuring that no data item is used before it has been assigned a value), and generating simulators from the specifications that can be used to ensure that the specifications are correct. In addition, SREM has a design technique, DCDS (distributed computing design system).

The power of SREM comes from the model underlying the whole technique, a finite state machine (Section 12.7). As a result of this formal model underlying SREM, it is possible to perform the consistency checking mentioned previously and to verify that performance constraints on the product as a whole can be met, given the performance of individual components. SREM has been used by the U.S. Air Force to specify two C³I software (command, control, communications, and intelligence) systems [Scheffer, Stone, and Rzepka, 1985]. Although SREM proved to be of great use in the classical analysis phase, it appears that the REVS tools employed later in the development cycle were considered less useful.

## 12.6 Entity-Relationship Modeling

The emphasis in structured systems analysis is on the operations, rather than the data, of the product to be built. Certainly, the data of the product are also modeled, but the data are secondary to the operations. In contrast, entity-relationship modeling (ERM) is a semiformal data-oriented technique for specifying a product. It has been widely used for over 30 years specifying databases [Chen, 1976]. In that application area, the emphasis is on the data. Of course, operations are needed to access the data, and the database must be organized in such a way as to minimize access times. Nevertheless, the operations performed on the data are less significant.

A simple entity-relationship diagram is shown in Figure 12.10, which models the relationships between authors, novels, and readers. There are three entities: Author, Novel, and Reader. The top relationship, writes, reflects that an author writes a novel. This is a one-to-many relationship, because one author can write more than one novel; this is reflected by the 1 next to Author and the n next to Novel. The entity-relationship diagram also shows two relationships between Novel and Reader. Both are one-to-many relationships. The relationship on the left models the fact that a reader may read many novels. Similarly, as shown on the

### FIGURE 12.10 A simple entity-relationship diagram.

![](img/9419ba816871e73387125a555808e12e_395_0.png)

### FIGURE 12.11 A many-to-many entity-relationship diagram.

![](img/9419ba816871e73387125a555808e12e_395_1.png)

### FIGURE 12.12 A more complex entity-relationship diagram.

![](img/9419ba816871e73387125a555808e12e_395_2.png)

right, a reader may own many novels. Two separate relationships are shown because a reader can read a novel without owning it, and a reader can buy a novel but not read it.

The next example is taken from the domain of suppliers and the parts they supply. Figure 12.11 shows a many-to-many relationship between parts and suppliers. That is, one supplier supplies many parts; conversely, a specific part can be obtained from many suppliers. This many-to-many relationship is reflected by the m n next to entity Supplier and the n next to entity Part.

More complex relationships are possible as well. For example, as shown in Figure 12.12, a part in turn may be viewed as consisting of a number of component Parts. Also, many-to-many-to-many relationships are possible. Consider the three entities Supplier, Part, and Project shown in that figure. A particular part may be supplied by several suppliers, depending on the project. Also, the various parts supplied for a specific project may come from different suppliers. A many-to-many-to-many relationship is necessary to model such a situation accurately.
