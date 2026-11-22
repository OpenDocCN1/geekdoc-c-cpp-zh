As you can see, incorporating PHP code into a predominantly HTML document is simply a matter of typing in the code because the PHP engine ignores everything outside the PHP start and end tags.

Save the contents of Listing 5.2 as `helloworld.php`, place it in your document root, and then view it with a browser. You should see the string `Hello World!` in a large, bold heading, as shown in Figure 5.2. If you were to view the document source, as shown in Figure 5.3, the listing would look exactly like a normal HTML document, because all of the processing by the PHP engine will have already taken place before the output gets to the browser for rendering.

![](bbox=[0.076, 0.322, 0.836, 0.678])

FIGURE 5.2 The output of helloworld.php as viewed in a browser.

You can include as many blocks of PHP code as you need in a single document, interspersing them with HTML however it makes sense. Although you can have multiple blocks of code in a single document, they combine to form a single continuous script as far as the PHP engine is concerned.