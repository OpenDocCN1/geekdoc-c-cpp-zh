Figure 5.38 shows the interaction of an information content node with other information nodes. As you can see, the integration of an information content node is very similar to an application node. The difference is in the types of INFORMATION PAYLOADS that are transmitted. The content of the document or media file is rarely transformed as it flows through an information supply chain; however, the tagging and other descriptive information is structured information and may be transformed as it flows between information nodes.

![](bbox=[0.055, 0.255, 0.485, 0.625])

Figure 5.38 Interaction of an information content node with other information nodes.

The numbers on the diagram in Figure 5.38 refer to these notes:

+   1. This is the information content node itself.
+   2. There are other information nodes exchanging information with it using information services.
+   3. The information content node may export or import information to/from an information store. Other information nodes could use this information store as an information-sharing mechanism.
+   4. The information content node may pass messages to/from a QUEUE MANAGER information node. The queue manager may distribute these messages further. This is a useful approach to distribute updates and alerts as they happen.
+   5. Information may be passed in an out of the information content node via an INFORMATION BROKER that is implementing an INFORMATION FLOW.