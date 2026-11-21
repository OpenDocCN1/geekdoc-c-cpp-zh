In this case the name of the Geo Policy currently assigned to our gateway Corporate-GW is called “Default Geo Policy”. Next we go to the Policy configuration screen and select the proper Geo Policy (if there is more than one):

![](bbox=[0.1, 0.203, 0.82, 0.71])

# Figure 8-97: Geo Policy for Specific Countries

If setting up Geo Policy for the first time, setting “Activation Mode” to “Monitor Only” as shown is highly recommended. Once log analysis has confirmed that the new Geo Policy will not disrupt production traffic, the Activation Mode can be set later to “Active”. Note also that the “Policy for other countries” is set to “Accept” which indicates we plan to explicitly block traffic with Geo Policy from the countries we don’t