# Figure 11. The declaration of the query interface plug-in

![](bbox=[0.19, 0.16, 0.77, 0.45])

end database. The query execution unit contains internal service extensions such as the query execution, the query results transformation (e.g., transforming the query results to the specific format such as XML, JSON, RDF graphs, or formatted text), and an aggregated query invocation that consists of the query execution and results transformations. The declaration of this plug-in into the SemanticLIFE master service is shown in the Figure 9.

# VQS Components Plug-In

This plug-in is the main implementation of our query system which contains the main features of the VQS. The services are mostly for internal use of the VQS querying process; however, some service extensions are offered to other external uses such as getting the “virtual” information, retrieving the VQS-UC, executing VQI queries, and getting the VQL-QT(s). The declaration of the VQS components plug-in into the SemanticLIFE framework is shown in Figure 10.

# VQS User Interface Plug-In

This plug-in is the top layer in the VQS architecture as it works interactively with the SemanticLIFE’s users. The query interface plug-in consists of functional windows (views) built on Eclipse RCP ViewParts and SWT widgets. These components are then organized in a separate Eclipse perspective associated with the main SemanticLIFE perspective. The declaration of the query interface plug-in into the “backbone” of the SemanticLIFE framework is shown in the Figure 11.

With the above declarations, each plug-in needs an interface to “plug” (register) into the SemanticLIFE plug-in infrastructure so that when the main application runs, all registered plug-ins will automatically be loaded.

# The Virtual Data Component

As mentioned in the previous section, the VDC contains the virtual information stored in a context ontology. The context ontology can be customized by the usage of the system and the user. For