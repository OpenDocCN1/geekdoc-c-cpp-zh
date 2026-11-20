As we have seen in the previous sections, the function $_GET['name'] will get (or obtain) the value for the variable called name that was passed as part of the url when the PHP page was called.
This variable is then displayed onscreen.

We can now check our code:

Save the PHP code and open your browser.
Make sure that M/WAMP is running and that the servers (i.e., Apache and MySQL) are active.

![](bbox=[0.12, 0.41, 0.52, 0.645])

Figure 10-43: Checking that the servers are active

Open the url

The page should display the following text:

name: myname

So at this stage we know that we can successfully pass a variable (i.e., to the PHP page.

Now, the next step is to query the database for this particular name. In other words, we will try to access a record/row that corresponds to a user