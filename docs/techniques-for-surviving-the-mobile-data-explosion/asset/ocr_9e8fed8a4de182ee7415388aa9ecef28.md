The storage of sensitive information increases the ways in which the information can be accessed but provides more security.

The fourth security approach is for the enterprise to provide an application which is just a remote display to an application running on the enterprise servers. The remote display will provide a way for the user to interact with the application on the enterprise servers. However, the information never leaves the enterprise intranet, except as transient video or graphics on the screen of the mobile device. This keeps the information secure, barring the presence of a malware that can do screen-scraping. However, the mobile application can only be used for enterprise applications when one is physically connected to the enterprise intranet. This also puts a significant load on the network because it exchanges a lot more bandwidth with the servers in the enterprise intranet. This approach is shown in Figure 13.3.

The right security approach to use will need to be determined by the enterprise as a trade-off exercise between the damages caused due to loss of sensitive information and the cost of implementing the security solution.

Let us now examine the second threat situation, that of a lost phone. Although the lost phone will likely have a password locking it, it is likely that a diligent attacker would be able to guess the password and access local data on the phone. There are various security mechanisms that an enterprise can use to counter this threat. Some of the mechanisms used for the previous threat can also be used in this situation.

Let us examine the efficacy of the previous mechanisms for this type of threat. Having a separate phone or auxiliary hardware device does not mitigate the risk since these are as likely to be lost as the primary personal phone itself. Similarly, the hypervisor solution alone is not effective in this case, since the attacker has access to both virtualized phones.

Keeping the sensitive information on the enterprise premises accessible only via a remote access protocol is effective since access can be cut off from the enterprise once the loss of the phone has been reported to the enterprise. There is a small window between the loss of the phone and the enterprise cutting off remote access to the device during which sensitive information is

![](bbox=[0.11, 0.75, 0.88, 0.9])

FIGURE 13.3 Remote display approach for security.