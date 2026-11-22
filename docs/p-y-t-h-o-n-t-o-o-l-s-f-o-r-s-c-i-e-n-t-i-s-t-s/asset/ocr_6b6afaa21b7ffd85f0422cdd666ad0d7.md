| Input (Reader) | Output (Writer) |
|---|---|
| read_csv() | to_csv() |
| read_excel() | to_excel() |
| read_hdf() | to_hdf() |
| read_sql() | to_sql() |
| read_json() | to_json() |
| read_html() | to_html() |
| read_stata() | to_stata() |
| read_clipboard() | to_clipboard() |
| read_pickle() | to_pickle() |

Besides loading external sources, you can create a DataFrame from many different types of input. These include 2D ndarrays, lists of lists or tuples, list of dictionaries or series, an existing DataFrame, and more.

In spite of all these choices, we’ll use seaborn’s load_dataset() method to load the penguins dataset. This specialized method reads a CSV-format dataset from the seaborn repository and returns a pandas DataFrame object. Enter the following in the new cell and press SHIFT-ENTER:

```
# Load penguins dataset:
df = sns.load_dataset('penguins')
```

> In this notebook, I’m using simple comments, such as # Load penguins dataset, as cell headers. To make proper headers, you can add a Markdown cell before each code cell, as described in Chapter 5.

In the previous code, we assigned the DataFrame to a variable named df. This is handy, as the name reflects the datatype. There’s no reason why you couldn’t use another name, however, such as penguins_df.

# Displaying the DataFrame and Renaming Columns

The first thing you’ll want to do after loading the data is look at it. For larger datasets such as penguins, pandas will show you part of the top and part of the bottom of a DataFrame by default. To see an example, enter the following, and then press CTRL-ENTER to execute the cell without leaving it:

```
# View dataframe head and tail:
df
```

To see the entire DataFrame in a scrollable output cell, place this command at the top of the cell and rerun it: pd.set_option('display.max_rows', None).