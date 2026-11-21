# # The Payment application

This chapter closes by presenting the operation, property settings, and code for a project that contains two forms that use the controls and coding techniques that were presented in this chapter. By studying the code for this application, you will get a better idea of how you can use these controls and techniques in your own applications.

# ## The operation

Figure 10-15 shows how the Payment application works. To start, this application displays the Customer form. On this form, the user must select a customer from the Customer Name combo box. Then, the user must click the Select Payment button to display the Payment dialog box and specify payment information for the selected customer.

Within the Payment dialog box, the user can select to charge the customer’s credit card and then enter the required information. Or, the user can select to bill the customer directly. In either case, the user can also indicate whether the selected method should be set as the default billing method.

To complete the Payment form, the user clicks the OK button. Then, control is returned to the Customer form and the payment information is displayed on that form. To save the payment information, the user clicks the Save button.