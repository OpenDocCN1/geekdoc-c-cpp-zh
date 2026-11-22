series, DataFrames come with many attributes and methods. For more information on these, see https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html.

By integrating index objects and labels into their structure, you can easily manipulate DataFrames. We'll look at some of this functionality as we work through the classification problem. You can also get up to speed on the basics by visiting the '10 Minutes to pandas' tutorial at https://pandas.pydata.org/docs/user_guide/10min.html.

# The Palmer Penguins Project

The Palmer Penguins dataset consists of 342 observations of Antarctic penguins from three islands in the Palmer Archipelago (Figure 20-1). It was made available through the Palmer Station Antarctica LTER (https://pallter.marine.rutgers.edu/).

![](bbox=[0.24, 0.35, 0.66, 0.61])

Figure 20-1: The location of Dream, Torgersen, and Biscoe Islands, Palmer Archipelago, Antarctica

Three different penguin species were sampled in the study. In order of decreasing body size, these are the Gentoo, Chinstrap, and Adélie (Figure 20-2).

![](bbox=[0.24, 0.75, 0.8, 0.84])

Figure 20-2: The three penguin species in the Palmer Penguins dataset, as drawn by Charles Joseph Hullmandel (courtesy of Wikimedia Commons)