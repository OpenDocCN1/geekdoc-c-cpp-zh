# Explanation

The introduction of the SAMEDAY alignment greatly enhanced the usefulness of the INTNX function. If you used the INTNX function in the preceding program without the SAMEDAY alignment, all of the dentist's patients would be coming in on the first of each month! Not a great plan. By using the SAMEDAY alignment, the function returns a date six months ahead, but on the same day of the month. Since this date may be a Saturday or Sunday, adjustments need to be made. In this program, it was decided that if the six month date fell on a Saturday or Sunday, a random day in the following week was to be chosen.

The expression ceil (ranuni (0) *5) produces a random integer from 1 to 5; the expression ceil (ranuni (0) * 5 + 1) produces a random integer from 2 to 6. For illustration purposes, the actual date six months from the visit date was not dropped from the data set so that you can see what happens if the follow-up date falls on a Saturday or Sunday. Here is the listing:

| Patient Number | Initial Date | Actual Day | Six Month Appt. |
| :--- | :--- | :--- | :--- |
| 001 | Wed, Jan 14, 09 | Tue, Jul 14, 09 | Tue, Jul 14, 09 |
| 002 | Sat, Jan 17, 09 | Fri, Jul 17, 09 | Fri, Jul 17, 09 |
| 003 | Sun, Jan 18, 09 | Fri, Jul 18, 09 | Tue, Jul 21, 09 |
| 004 | Mon, Jan 19, 09 | Sun, Jul 19, 09 | Wed, Jul 22, 09 |
| 005 | Mon, Jan 19, 09 | Sun, Jul 19, 09 | Fri, Jul 24, 09 |
| 006 | Tue, Jan 20, 09 | Mon, Jul 20, 09 | Mon, Jul 20, 09 |
| 007 | Sun, Jan 11, 09 | Sat, Jul 11, 09 | Mon, Jul 13, 09 |
| 008 | Sat, Jan 17, 09 | Fri, Jul 17, 09 | Fri, Jul 17, 09 |

# Using the INTNX Function to Determine Starting Boundaries for Multi-Day Intervals

Interval boundaries are straightforward for intervals such as years, quarters, and months. However, suppose you want to create 12-day intervals. How many 12-day intervals are there from January 1, 2004, to January 11, 2004? How many boundaries have you crossed? The