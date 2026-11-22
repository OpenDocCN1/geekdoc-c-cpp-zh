Notice how, in these examples, you were able to work with the array without explicitly iterating over every element. Again, this is one of the great strengths of NumPy.

# Generating Pseudorandom Numbers

NumPy comes with functions for creating arrays from different types of probability distributions. These are useful for tasks such as generating randomized data to test machine learning models, creating data distributions with a known shape or distribution, randomly drawing data for a Monte Carlo simulation, and so on. They're also at least an order of magnitude faster than similar functions in Python's built-in random module.

Table 18-7 lists some of the functions you can find in np.random. For the full list, visit https://numpy.org/doc/stable/reference/random/index.html.

| Function | Description |
| :--- | :--- |
| beta | Draw samples from a Beta distribution |
| binomial | Draw samples from a binomial distribution |
| chisquare | Draw samples from a chi-square distribution |
| gamma | Draw samples from a Gamma distribution |
| normal | Draw random samples from a normal (Gaussian) distribution |
| permutation | Return a permuted range or random permutation of a sequence |
| power | Draw from a power function distribution |
| rand | Create an array of a given shape populated with random samples from a uniform distribution over [0, 1) |
| randint | Return random integers from low (inclusive) to high (exclusive) |
| randn | Return a sample (or samples) from the "standard normal" distribution |
| random | Return random floats in the half-open interval [0.0, 1.0) |
| seed | Change the seed for the random number generator |
| shuffle | Randomly permute a sequence in-place |
| uniform | Draw samples from uniform distribution over half-open interval (low, high) |

# Reading and Writing Array Data

NumPy can load and save data from and to disk in both binary and text format. Supported text formats are *.txt and *.csv. Generally, you will want to use the pandas library, built on NumPy, to work with text or tabular data. We look at pandas in Chapter 20.