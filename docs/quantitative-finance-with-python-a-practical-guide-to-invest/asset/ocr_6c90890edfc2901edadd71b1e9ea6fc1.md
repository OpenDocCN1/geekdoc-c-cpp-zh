The primary features and functionality of a Data Frame object, including the ability to merge, aggregate and transform data frames, is summarized in the following list:

+   • Accessing Rows or Columns in DataFrames

+   – We can use the **loc** method to access a group of rows and columns by label(s) or a boolean array in the given DataFrame. This is helpful to extract a useful subset from the original table. Here is a simple example:

```
1 # use the dataframe in the melt example
2 df.set_index('date', inplace=True)
3 df.loc['2021-2-20'] # row access
4 df.loc[['2021-2-20']] # subtable
5 df.loc[:, ['SPY', 'AAPL']] # subtable
```

+   – Instead of accessing columns and rows by name/label, we can use their index numbers with the **iloc** method. Here is a simple example:

```
1 df.iloc[0] # row access
2 df.iloc[[0]] # subtable
3 df.iloc[:, [0, 1]] # subtable
```

+   • Merging DataFrames

+   – An important feature of Dataframes is the ability to merge columns on an index (often a date). Here is a simple example:

```
1 dfSPY = pd.DataFrame(data=np.random.randn(size=(5, 1)),
2 index=['2014', '2015', '2016', '2017',
3 2018'], columns=['SPY'])
4 dfQQQ = pd.DataFrame(data=np.random.randn(size=(5, 1)),
5 index=['2014', '2015', '2016', '2017',
6 2018'], columns=['QQQ'])
7 dfSPY.join(dfQQQ)
```

+   – As in SQL, we can define different inner and outer JOIN types when doing this.

+   • Concatenating and Appending DataFrames

+   – Another important feature of Dataframes is the ability to concatenate or append rows. Here is a simple example:

```
1 dfSPYOld = pd.DataFrame(data=np.random.randn(size=(5, 1)),
2 index=['2013', '2009', '2010', '2011', '2012'], columns=['SPY'])
3 dfSPYNew = pd.DataFrame(data=np.random.randn(size=(5, 1)),
4 index=['2014', '2015', '2016', '2017',
5 2018'], columns=['SPY'])
6 dfSPY = pd.concat([dfSPYOld, dfSPYNew])
```