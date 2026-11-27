Program 10-19 shows how the class is used. The funds array is initialized with the 15 donation values.

# Program 10-19

```
# # This program shows the donations made to the United Cause
# # by the employees of CC Graphics, Inc. It displays
# # the donations in ascending order, and then
# # and in the original order they were received.
# #

import operator

# Constants
NUM_DAYS = 15

def main():
    # Donation funds
    donations = [5, 25, 5, 25, 10,
                 -2, 25, 5, 25, 10,
                 10, 25, 10, 25, 10]

    Donation.funds = donations

    # Display the donations sorted in ascending order (ascending)
    print('The donations sorted in ascending order are:')
    Donation.show_funds()

    # Display the donations in their original order (original)
    print('The donations in their original order are:')
    Donation.show_funds()

main()
```

Program Output
The donations sorted in ascending order are:
5 5 5 5 5 10 10 10 10 10 25 25 25 25 25
The donations in their original order are:
5 25 5 25 10 25 5 25 10 10 25 10 25 10

When the `CharitableDonation` object is defined, the value 15 is passed to the constructor's `num_days` parameter and the array is passed to the `funds` parameter.
The `show_funds` function is called to display the donation values in ascending order (by using the `sort_array` array to display them), and the `show_member_function` is called to display the values in their original order.

# 10.14 Tying It All Together: Pardon Me, Do You Have the Time?