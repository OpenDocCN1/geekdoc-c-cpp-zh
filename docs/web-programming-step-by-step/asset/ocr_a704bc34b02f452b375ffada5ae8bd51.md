# # Developing Adventure Recommender

Choose characteristics a developing nation you'd like to visit

# ## Which continent and language(s) do you prefer?

![](bbox=[0.18, 0.165, 0.43, 0.245])

Figure 13.6 Developing World Adventure Recommender, index page

The desired appearance for the results page is shown in Figure 13.7.

# # Developing Adventure Recommender

Countries that fit your preferences for your next adventure are:

+   - Latvia
+   - North Korea
+   - South Korea

Figure 13.7 Developing World Adventure Recommender, results page

A complex page like this is best completed in stages. Here is a rough outline of how to approach this problem step-by-step:

+   1. Write the index page, but leave the continents and language list boxes unpopulated. This page will have no PHP and no SQL, but will provide the framework for us to use PHP and SQL to populate the list boxes.
+   2. Apply basic styles to the index page with CSS.
+   3. Using the MySQL client, figure out the SQL that returns all the continents and languages stored in our database.
+   4. Add the PHP / PDO code that queries the database from our index page and fills in the list boxes' values with the countries and languages.
+   5. Write the HTML skeleton for the results page.
+   6. Using the MySQL client, figure out the SQL needed to recommend countries to visit.
+   7. Programmatically build the SQL query above and write PHP functions to retrieve the recommendations and display them to the user.

# ## 13.5.1 Index Page

We'll first tackle the index page. This will be stored as index.php and contain a form that will allow the user to input their preferences for the next developing nation they want to visit.

# ### Initial HTML Content

First we will write a stub version of this page, ignoring the fact we have to populate the list boxes with data the user can choose. Its code is shown in Example 13.55. Referring back to Figure 13.6, the page consists of a level-1 heading with an image and text for the site logo, an explanatory paragraph, and a form with a level-2 heading asking the user their preferences, one list box with choices