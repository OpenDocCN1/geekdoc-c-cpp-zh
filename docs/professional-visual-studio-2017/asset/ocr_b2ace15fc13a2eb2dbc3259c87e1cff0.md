for you.

+   5. You can do the same for the Save method by right-clicking and selecting the Generate ‘Customer.Save’ option from the Quick Actions and Refactorings list.

NOTE

When you generate a method stub in this manner, you might notice that the method is always marked as being internal. The reason for this has to do with a “best practices” approach that Microsoft code-generator is taking. Specifically, it is giving the minimum access required for a method to be invoked from the call site. An internal method can be called from within the assembly but is not accessible from outside the assembly. This meets the security best practice of “least privilege.”

If the undefined code that you want to generate is a type, you have the option to Generate Class or Generate New Type. If you select Generate New Type, the Generate Type dialog displays (see Figure 7-13). This dialog gives you more options to configure your new type, including class, enumeration, interface, or structure; if the new type should be public, private, or internal; and where the new type should go.