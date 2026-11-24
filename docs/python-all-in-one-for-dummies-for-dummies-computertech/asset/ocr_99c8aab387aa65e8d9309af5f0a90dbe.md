```
df_states = pd.DataFrame.from_dict(data_array)
# Now back in dataframe land
import matplotlib.pyplot as pit
import seaborn as sb
print (df_states)
df_states.plot(kind='bar', x='State', y= 'Percent')
pit.show()
```

![](bbox=[0.24, 0.28, 0.69, 0.55])

FIGURE 3-4: Bar chart of Medicare % paid per state for 554.

Do you already have seaborn on your Raspberry Pi (and if you have installed MatPlotLib, you probably already do)? To find out, run the MedicareQuery4.py example Python program. If you don’t have seaborn installed, then run the following command:

```
sudo apt-get install python3-seaborn
```

# Looking for the Most Polluted City in the World on an Hourly Basis

Just one more quick example. There is another public database on BigQuery, OpenAQ, which contains air-quality measurements from 47 countries around the world. And this database is updated hourly, believe it or not.