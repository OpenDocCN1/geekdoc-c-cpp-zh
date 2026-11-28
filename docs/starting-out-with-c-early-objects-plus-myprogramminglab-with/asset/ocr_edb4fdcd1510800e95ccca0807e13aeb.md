Notice that some of the nouns are repeated. The following lists all of the nouns without duplicating any of them.

| address | foreign cars | Porsche |
|---|---|---|
| BMW | Joe's Automotive Shop | sales tax |
| car | make | service quote |
| cars | manager | shop |
| customer | Mercedes | telephone number |
| estimated labor charges | model | total estimated charges |
| estimated parts charges | name | year |

# Refine the List of Nouns

The nouns that appear in the problem description are merely candidates to become classes. It might not be necessary to make classes for them all. The next step is to refine the list to include only the classes that are necessary to solve the particular problem at hand. Here are the common reasons that a noun can be eliminated from the list of potential classes.

# Some of the nouns really mean the same thing.

In this example, the following sets of nouns refer to the same thing:

+   - cars and foreign cars both refer to the general concept of a car.
+   - Joe's Automotive Shop and shop both refer to the same shop.

We can settle on a single class for each of these. In this example we will arbitrarily eliminate foreign cars from the list, and use the word cars. Likewise we will eliminate Joe's Automotive Shop from the list and use the word shop. The updated list of potential classes is:

| address | foreign cars | Porsche |
|---|---|---|
| BMW | ~~Joe's Automotive Shop~~ | sales tax |
| car | make | service quote |
| cars | manager | shop |
| customer | Mercedes | telephone number |
| estimated labor charges | model | total estimated charges |
| estimated parts charges | name | year |

# Some nouns might represent items that we do not need to be concerned with in order to solve the problem.

A quick review of the problem description reminds us of what the application should do: print a service quote. To do this, two of the potential classes we have listed are not needed.

+   - We can cross shop off the list because our application only needs to be concerned with individual service quotes. It doesn't need to work with or determine any company-wide information. If the problem description asked us to keep a total of all the service quotes, then it would make sense to have a class for the shop.
+   - We will also not need a class for the manager because the problem statement does not ask us to process any information about the manager. If there were multiple shop managers, and the problem description asked us to record which manager wrote each service quote, it would make sense to have a class for the manager.