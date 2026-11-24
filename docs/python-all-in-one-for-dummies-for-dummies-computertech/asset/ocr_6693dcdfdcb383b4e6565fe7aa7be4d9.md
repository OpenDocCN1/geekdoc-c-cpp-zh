| Column | Type | Description |
| :--- | :--- | :--- |
| provider_state | STRING | The state in which the provider is physically located. |
| provider_zipcode | INTEGER | The zip code in which the provider is physically located. |
| drg_definition | STRING | The code and description identifying the MS-DRG. MS-DRGs are a classification system that groups similar clinical conditions (diagnoses) and the procedures furnished by the hospital during the stay. |
| hospital_referral_region_description | STRING | The hospital referral region (HRR) in which the provider is physically located. |
| total_discharges | INTEGER | The number of discharges billed by the provider for inpatient hospital services. |
| average_covered_charges | FLOAT | The provider's average charge for services covered by Medicare for all discharges in the MS-DRG. These will vary from hospital to hospital because of differences in hospital charge structures. |
| average_total_payments | FLOAT | The average total payments to all providers for the MS-DRG including the MSDRG amount, teaching, disproportionate share, capital, and outlier payments for all cases. Also included in 5 average total payments are co-payment and deductible amounts that the patient is responsible for and any additional payments by third parties for coordination of benefits. |
| average_medicare_payments | FLOAT | The average amount that Medicare pays to the provider for Medicare's share of the MS-DRG. Average Medicare payment amounts include the MS-DRG amount, teaching, disproportionate share, capital, and outlier payments for all cases. Medicare payments do not include beneficiary co-payments and deductible amounts nor any additional payments from third parties for coordination of benefits. |

Using nano (or any other text editor) enter the following code into your editor and then save it as MedicareQuery1.py:

```
import pandas as pd
from google.cloud import bigquery

# set up the query

QUERY = """
SELECT provider_city, provider_state, drg_definition,
    average_total_payments, average_medicare_payments
FROM 'bigquery-public-data.cms_medicare.inpatient_charges_2015'
WHERE provider_city = "GREAT FALLS" AND provider_state = "MT"
```