# # TIME IN POWER FOR LEADERS OF COUNTRIES: EXAMPLE

The main data set that I will use to illustrate competing risks analysis was constructed by Bienen and van de Walle (1991). They identified a fairly exhaustive set of primary leaders of all countries worldwide over the past 100 years or so. For each leader, they determined the number of years in power and the manner by which he or she lost power. Each period of leadership is called a spell. The mode of exit for a leader from a position of power was classified into three categories:

+   - death from natural causes
+   - constitutional means
+   - nonconstitutional means (including assassination).

Clearly, it is unreasonable to treat all three types as equivalent. While constitutional and nonconstitutional exits might have similar determinants, death from natural causes is clearly a distinct phenomenon.

The data set included the following variables:

+   - YEARS Number of years in power, integer valued. Leaders in power less than 1 year were coded 0.
+   - LOST 0=still in power in 1987; 1=exited by constitutional means; 2=death by natural causes; and 3=nonconstitutional exit.
+   - MANNER How the leader reached power: 0=constitutional means; 1=nonconstitutional means.
+   - START Year of entry into power.
+   - MILITARY Background of the leader: 1=military; 0=civilian.
+   - AGE Age of the leader, in years, at the time of entry into power.
+   - CONFLICT Level of ethnic conflict: 1=medium or high; 0=low.
+   - LOGINC Natural logarithm of GNP per capita (dollar equivalent) in 1973.
+   - GROWTH Average annual rate of per capita GNP growth between 1965–1983.
+   - POP Population, in millions (year not indicated).
+   - LAND Land area, in thousands of square kilometers.
+   - LITERACY Literacy rate (year not indicated).
+   - REGION =Middle East; 1=Africa; 2=Asia; 3=Latin America; and 4=North America, Europe, and Australia.