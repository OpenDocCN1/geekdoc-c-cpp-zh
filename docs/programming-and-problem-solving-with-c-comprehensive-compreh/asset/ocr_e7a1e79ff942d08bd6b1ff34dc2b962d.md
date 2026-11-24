be a precondition for the program? In this case, we included no tests for formatting because the billing program is given the task to process a file with a certain format. If we had decided to include some checks, how would the program recognize errors? For example, how would the application recognize that an address contains only one line? It might check that the second line of the address contains both numbers and letters—but what if the name line is missing? And if the program did check for correct formatting, what should it do in the case of errors? When checking the formatting of the input becomes more complicated than the required calculations, make the correct format a precondition.

Given that the program assumes correct input, which cases do we need to check for during testing? In testing the LawnCare application we need to have customers who have no jobs, one job, and more than one job. We also need runs with no customers, one customer, and more than one customer.

The following input file contains multiple customers with varying numbers of jobs. You are asked to test the program with no customers and one customer in the Case Study Follow-Up exercises.

# Input File LawnCare.txt

![](bbox=[0.15, 0.42, 0.85, 0.81])

Output File Lawn.out