| Item | Value |
|---|---|
| Ask | 115.60 x 700 |
| Day&#x27;s Range | 115.43 - 117.20 |
| 52 Week Range | 89.47 - 118.69 |
| Volume | 30,586,265 |
| Avg. Volume | 32,011,239 |
| Market Cap | 617.59B |
| Beta | 1.42 |
| PE Ratio (TTM) | 13.94 |
| EPS (TTM) | N/A |
| Earnings Date | N/A |
| Dividend &amp; Yield | 2.28 (1.97%) |
| Ex-Dividend Date | N/A |
| 1y Target Est | N/A |

As you can see from the above example, each table item prints on its own line. In the example below, I'm searching for the EPS of a stock so I can calculate PE ratio based on current stock price and Earnings Per Share (EPS). Notice the EPS has a TTM (Trailing Twelve Months) symbol meaning the EPS is a calculation for the most recent twelve months. Websites change all the time, so scraping code will constantly need to be adjusted in order to extract accurate results.

Create your own dictionary of the values you want using both query API and finance scraping.

```
```python
#eps.py
import json
import urllib
from pprint import pprint
from BeautifulSoup import *
```
```