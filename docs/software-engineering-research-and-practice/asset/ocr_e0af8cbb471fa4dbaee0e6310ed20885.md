Accordingly, the resultant Object-Z classes are identified as shown in the hierarchical structuring of schemata depicted in Figure 6. The arrows pointing to a class indicate the classes originating from that class.

![](bbox=[0.09, 0.18, 0.49, 0.26])

Fig. 6. Structure of classes (partial, redrawn from [14])

Such a description realizes our aim of showing the type of diagramming methodology and some of the results of the work of Dongmo and van der Poll [14]. We also contrast it side by side with a model of the same scenario using FM.

Figure 7 shows the FM depiction of our understanding of this case study. If some details of the scenario have been misunderstood, the general diagramming methodology is not affected; the figure can easily be modified.

In the figure, first, the returned item is received by the helper (1) and processed (2). Such processing triggers the following:

+   - Creation of a request to validate the item invoice (3)
+   - Creation of an Internet request to initiate communication (4)

The request to communicate flows to the network (5), where it is processed (6) to create a permission (7) that flows to the helper (8).

Upon receiving such permission, the helper releases the request to validate the item invoice (9) that flows to the network (10) and is delivered to the provider (11). Processing the request (12) creates a response (13) that we assume is OK; this response flows to the network (14) and then to the helper (15).

![](bbox=[0.09, 0.4, 0.91, 0.87])

Fig. 7. FM representation of the case study