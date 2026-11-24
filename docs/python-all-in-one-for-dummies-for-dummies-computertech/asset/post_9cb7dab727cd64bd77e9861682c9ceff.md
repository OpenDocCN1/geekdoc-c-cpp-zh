
![](img/dcee1ad8be3cf272156328b546ca6285_463_0.png)

## Number of diamonds in each clarity type

Using nano (or your favorite text editor), open up a file called Plot_Count_Clarity.py and enter the following code:

```python
# Looking at the Shiny Diamonds

# import the pandas and numpy library
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

import matplotlib.pyplot as plt

# count the number of each textual type of clarity

clarityIndexes = df['clarity'].value_counts().index.tolist()
clarityCount = df['clarity'].value_counts().values.tolist()

print(clarityIndexes)
print(clarityCount)

plt.bar(clarityIndexes, clarityCount)
plt.show() # or plt.savefig('name.png')
```

Run your program. The result is shown in Figure 2-2.

![](img/dcee1ad8be3cf272156328b546ca6285_464_0.png)

FIGURE 2-2: Diamond clarity count in each type.

Again, remember that diamond clarity is measured by how obvious inclusions are within the diamond: FL, IF, VVS1, VVS2, VS1, VS2, SI1, SI2, I1, I2, I3 (in order from best to worst: FL = flawless, I3= level 3 inclusions). Note that we had no flawless diamonds in our diamond database.

By this graph, we can see that the medium-quality diamonds SI1, VS2, and SI2 are most represented in our diamond dataset.

## Number of diamonds in each color type

I looked at clarity, now let's look at color type in our pile of diamonds. Using nano (or your favorite text editor), open up a file called Plot_CountColor.py and enter the following code (which generates Figure 2-3):

```python
# Looking at the Shiny Diamonds

# import the pandas and numpy library
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

import matplotlib.pyplot as plt

# count the number of each textual type of color
colorindexes = df['color'].value_counts().index.tolist()
colorcount = df['color'].value_counts().values.tolist()

print(colorindexes)
print(colorcount)

plt.bar(colorindexes, colorcount)
plt.show() # or plt.savefig('name.png')
```

Run your program.

![](img/dcee1ad8be3cf272156328b546ca6285_465_0.png)

The color “G” represents about 25 percent of our sample size. That “G” is almost colorless. The general rule is less color, higher price. The exceptions to this are the pinks and blues, which are outside of this color mapping and sample.

## Using Pandas for finding correlations: Heat plots

The last plot I am going to show you is called a heat plot. It is used to graphically show correlations between numerical values inside our database. In this plot we take all the numerical values and create a correlation matrix that shows how closely they correlate with each other. To quickly and easily generate this graph, we use another library for Python and MatPlotLib called seaborn. Seaborn provides an API built on top of MatPlotLib that integrates with pandas DataFrames, which makes it ideal for data science.

If you don’t already have seaborn on your Raspberry Pi (and if you have installed MatPlotLib, you probably already do). Run the example Python program Plot_Heat.py to find out whether you do. If not, then run the following command:

```
sudo apt-get install python3-seaborn
```

Using nano (or your favorite text editor), open up a file called Plot_Heat.py and enter the following code:

```python
# Looking at the Shiny Diamonds

# import the pandas and numpy library
import numpy as np
import pandas as pd

import matplotlib.pyplot as plt
import seaborn as sns

# read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

# drop the index column
df = df.drop('Unnamed: 0', axis=1)

f, ax = plt.subplots(figsize=(10, 8))
corr = df.corr()
sns.heatmap(corr, mask=np.zeros_like(corr, dtype=np.bool),
            cmap=sns.diverging_palette(220, 10, as_cmap=True),
            square=True, ax=ax)

plt.show()
```

Run the program and feast on some real data visualization in Figure 2-4.

The first thing to notice about Figure 2-4 is that the more red the color, the higher the correlation between the two variables. The diagonal stripe from top left to bottom right shows that, for example, carat correlates 100 percent with carat. No surprise there. The x, y, and z variables quite correlate with each other, which says that as the diamonds in our database increase in one dimension, they increase in the other two dimensions as well.

How about price? As carat and size increases, so does price. This makes sense. Interestingly, depth (The height of a diamond, measured from the culet to the table, divided by its average girdle diameter) does not correlated very strongly at all with price and in fact is somewhat negatively correlated.

![](img/dcee1ad8be3cf272156328b546ca6285_467_0.png)

It is amazing the amount of inferences you can draw from this kind of a map. Heat maps are fabulous for spotting general cross-correlations in your data.

It would be interesting to see the correlation between color/clarity and price. Why isn’t it on this chart? This is because those columns are textual, and you can do only correlations on numerical values. How could you fix that? By substituting a numerical code (1–8, for example) for each color letter and then re-generating the heat chart again. The same technique can be used on diamond clarity.

- Learning how to get access to really big data
- Learning how to use the Google Cloud BigQuery
- Building your first queries
- Visualizing some results with MatPlotLib

# Chapter 3

## Using Big Data from the Google Cloud

Up to this point, we have been dealing with some relatively small sets of data. Now we are going to use some big data — in some cases, very big data that change every hour!

Sometimes we are working on a powerful enough computer that we can download a large dataset like these, but not every big dataset can be downloaded. For that matter, not all datasets legally can be downloaded. And in the case of the air quality database, you would have download a new version every hour. In cases like those, it’s better to leave the data where it is and use the cloud to do the work.

One interesting ramification of doing the heavy lifting in the cloud is that your computer doesn’t have to be very big or fast. Just let the cloud do the database and analysis work.

## What Is Big Data?

Big data refers to datasets that are too large or complex to be dealt with using traditional data-processing techniques. Data with many cases and many rows offer greater accessibility to sophisticated statistical techniques, and they generally lead to a smaller false discovery rate. As we discuss in Chapter 1 of this minibook, big data is becoming more and more prevalent in our society as the number of computers and sensors are proliferating and creating more and more data at an ever-increasing rate.

In this chapter, we talk about using the cloud to access these large databases using Python and Pandas and then visualizing the results on a Raspberry Pi.

## Understanding the Google Cloud and BigQuery

Well, sometimes to access Big Data, you need to use a BigQuery. It is important to understand that you aren't just storing the data up in the cloud, you are also using the data analysis tools in the cloud. Basically, you are using your computer to command what these computers up in the cloud do with the data.

## The Google Cloud Platform

The Google Cloud Platform is a suite of cloud computing services that run on the same infrastructure as Google end-user products such as Google Search and YouTube. This is a cloud strategy that has been successfully used at Amazon and Microsoft. Using your own data services and products to build a cloud offering really seems to produce a good environment for both the user and the company to benefit from advances and improvements to both products and clouds.

The Google Cloud Platform has over 100 different APIs (application programming interfaces) and data service products available for data science and artificial intelligence uses. The primary service we use in this chapter is the Google API called BigQuery.

## BigQuery from Google

A REST (Representational State Transfer) software system is a set of code that defines a set of communication structures to be used for creating web services, typically using http and https requests to communicate. This provides a large set of interoperability for different computers with different operating systems trying to access the same web service.
