+   • Total selling price of the portion ready to ship (the number of spools ready to ship times $100).

+   • Total shipping and handling charges on the portion ready to ship.

+   • Total of the order ready to ship.

The shipping and handling parameter in the second function should have the default argument 10.00.

# 14. Overloaded Hospital

Write a program that computes and displays the charges for a patient’s hospital stay. First, the program should ask if the patient was admitted as an in-patient or an out-patient. If the patient was an in-patient the following data should be entered:

If the patient was an in-patient the following data should be entered:

+   • The number of days spent in the hospital

+   • The daily rate

+   • Charges for hospital services (lab tests, etc.)

+   • Hospital medication charges.

If the patient was an out-patient the following data should be entered:

+   • Charges for hospital services (lab tests, etc.)

+   • Hospital medication charges.

Use a single, separate function to validate that no input is less than zero. If it is, it should be re-entered before being returned.

Once the required data has been input and validated, the program should use two overloaded functions to calculate the total charges. One of the functions should accept arguments for the in-patient data, while the other function accepts arguments for out-patient data. Both functions should return the total charges.

# 15. Population

In a population, the birth rate is the percentage increase of the population due to births, and the death rate is the percentage decrease of the population due to deaths. Write a program that asks for the following:

+   • The starting size of a population (minimum 2)

+   • The annual birth rate

+   • The annual death rate

+   • The number of years to display (minimum 1)

The program should then display the starting population and the projected population at the end of each year. It should use a function that calculates and returns the projected new size of the population after a year. The formula is

```
N = P(1 + B)(1 - D)
```

where N is the new population size, P is the previous population size, B is the birth rate, and D is the death rate. Annual birth rate and death rate are the typical number of births and deaths in a year per 1000 people, expressed as a decimal. So, for example, if there are normally about 32 births and 26 deaths per 1000 people in a given population, the birth rate would be .032 and the death rate would be .026.