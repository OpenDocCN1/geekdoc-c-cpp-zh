![](bbox=[0.316, 0.136, 0.786, 0.306])

Figure 11.6 Further effects of changes in generateIndex.

Are we done? No, our change points were the generateIndex method and the addElement method, so we need to look at how addElement affects surrounding software also. It looks like addElement affects the elements collection (see Figure 11.7).

We can look to see what elements affects, but we've done that already because generateIndex affects elements.

The whole sketch appears in Figure 11.8.

![](bbox=[0.48, 0.52, 0.62, 0.65])

Figure 11.7 addElement affects elements.

The only way that users of the InMemoryDirectory class can sense effects is through the getElementCount and getElement methods. If we can write tests at those methods, it appears that we should be able to cover all of the effects of our change.