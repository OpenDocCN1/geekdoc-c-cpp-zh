# Breaking down the code

First, we import our libraries. Note the `google.cloud` library and the `bigquery` import:

```
import pandas as pd
from google.cloud import bigquery
```

Next we set up the SQL query used to fetch the data we are looking for into a pandas DataFrame for us to analyze:

```
# set up the query
QUERY = """
SELECT provider_city, provider_state, drg_definition,
average_total_payments, average_medicare_payments
FROM bigquery-public-data.cms_medicare.inpatient_charges_2015
WHERE provider_city = 'GREAT FALLS' AND provider_state = 'MT'
ORDER BY provider_city ASC
LIMIT 1000
"""
```

See the structure of the SQL query? We SELECT the columns that we want that are given in Table 3-1 FROM the database bigquery-public-data.cms_medicare. inpatient_charges_2015 only WHERE the provider_city is GREAT FALLS and the provider_state is MT. Finally we tell the system to order the results by ascending alphanumeric order by the provider_city. Which, since we only selected one city, is somewhat redundant.

Remember to replace the json filename below with your authentication file. This one won’t work.

```
client = bigquery.Client.from_service_account_json(
    'MedicareProject2-123xxxxxxef413.json')
```

Now we fire the query off to the BigQuery cloud:

```
query_job = client.query(QUERY)
```

And we translate the results to our good friend the Pandas DataFrame:

```
df = query_job.to_dataframe()
```