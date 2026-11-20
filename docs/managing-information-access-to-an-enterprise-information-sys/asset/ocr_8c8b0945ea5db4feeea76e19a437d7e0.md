![](bbox=[0.27, 0.09, 0.58, 0.41])

Figure 9-30 Create message property wizard

The final step is to configure the Receive and Pick activities to use the correlation set.

+   1. Highlight the Receive activity of the process and go to the Correlation tab in the Attributes view of the BPEL editor.
+   2. Click Add to add a correlation set. Because you have defined only one correlation set, you do not have to select the correlation set to add.
+   3. The Direction column indicates whether the message is sent or received. For the Receive activity, select the Receive setting.
+   4. The Initiation column indicates whether the activity initializes the properties of the correlation set. For the Receive activity, select Yes. Figure 9-31 shows the settings for the Receive activity.

![](bbox=[0.27, 0.705, 0.82, 0.85])

Figure 9-31 Correlation settings for the Receive activity