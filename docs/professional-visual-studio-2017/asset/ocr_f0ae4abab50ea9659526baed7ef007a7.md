replacement keys. Upon any instances of these keys being found, they will be replaced by the appropriate replacement values. In this case, look for the line specifying that the BackColor is Silver, and replace it with the new color supplied by the user.
The class library containing the implementation of the IWizard interface must be a strongly named assembly capable of being placed into the GAC. To ensure this, use the Signing tab of the Project Properties dialog to generate a new signing key, as shown in Figure 11-7.

![](bbox=[0.12, 0.3, 0.88, 0.71])

# FIGURE 11-7

After you check the Sign the Assembly check box, there will be no default value for the key file. To create a new key, select <New ...> from the drop-down list. Alternatively, you can use an existing key file using the <Browse ...> item in the drop-down list.

# Generating the Extended Project Template