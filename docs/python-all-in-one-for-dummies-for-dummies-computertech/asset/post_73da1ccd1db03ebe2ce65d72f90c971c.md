
BigQuery is based on a RESTful web service (think of contacting web pages with URL addresses that ask specific questions in a standard format and then getting a response back just like a browser gets a webpage) and a number of libraries for Python and other languages hide the complexity of the queries going back and forth.

Abstraction in software systems is key to making big systems work and reasonable to program. For example, although a web browser uses HTML to display web pages, there are layers and layers of software under that, doing things like transmitting IP packets or manipulating bits. These lower layers are different if you are using a wired network or a WiFi network. The cool thing about abstraction here is up at the webpage level, we don’t care. We just use it.

BigQuery is a serverless model. This means that BigQuery has about the highest level of abstraction in the cloud community, removing the user’s responsibility for worrying about spinning up VMs (bringing new virtual machines online in the cloud), RAM, numbers of CPUs, and so on. You can scale from one to thousands of CPUs in a matter of seconds, paying only for the resources you actually use. Understand that in this book, Google will let you use the cloud for free, so you won’t even have to pay at all during your trial.

BigQuery has a large number of public big-data datasets, such as those from Medicare and NOAA (National Oceanic and Atmospheric Agency). We make use of these datasets in our examples below.

One of the most interesting features of BigQuery is the ability to stream data into BigQuery on the order of millions of rows (data samples) per second, data you can start to analyze almost immediately.

We will be using BigQuery with the Python library pandas. The Python library google.cloud provides a Python library that maps the BigQuery data into our friendly pandas DataFrames familiar from Chapter 2.

## Computer security on the cloud

We would be remiss if we didn’t talk just a little bit about maintaining good computer security when using the cloud. Google accomplishes this by using the IAM (identity and access management) paradigm throughout its cloud offerings. This lets administrators authorize who can take what kind of action on specific resources, giving you full control and visibility for simple projects as well as finely grained access extending across an entire enterprise.

We show you how to set up the IAM authentication in the sections that follow.

## THE MEDICARE PUBLIC DATABASE

Medicare is the national health insurance program (single payer) in the United States administered by the Centers for Medicare and Medicaid Services (CMS). It provides health insurance for Americans aged 65 and over. It also provides health insurance to younger people with certain disabilities and conditions. In 2017 it provided health insurance to over 58 million individuals.

With 58 million individuals in the system, Medicare is generating a huge amount of big data every year. Google and CMS teamed up to put a large amount of this data on the BigQuery public database so you can take a peek at this data and do some analytics without trying to load it all on your local machine. A home computer, PC or Raspberry Pi, won't hold all the data available.

## Signing up on Google for BigQuery

Go to cloud.google.com and sign up for your free trial. Although Google requires a credit card to prove you are not a robot, they will not charge you even when your trial is over without you manually switching over to a paid account. If you exceed $300 during your trial (which you shouldn't), Google will notify you but will not charge you.

The $300 limit to the trial should be plenty enough to allow you to do a bunch of queries and learning on the BigQuery cloud platform.

## Reading the Medicare Big Data

Now we show you how to set up a project and get your authentication.json file to start using BigQuery on your own Python programs.

## Setting up your project and authentication

To access the Google cloud you will need to set up a project and then receive your authentication credentials from Google to be able to use their systems. The following steps will show you how to do this:

- 1. Go to https://console.developers.google.com/ and sign in using your account name and password generated earlier.
- 2. Next, click the My First Project button up in the upper-left corner of the screen.

It shows you a screen like the one in Figure 3-1.

- 3. Click the New Project button on the pop-up screen.

![](img/dcee1ad8be3cf272156328b546ca6285_472_0.png)

FIGURE 3-1: The Select a Project page on the Google Cloud.

- 4. Fill out your project name as MedicareProject and click Create.
- 5. Next, select your project, MedicareProject, from the upper-left menu button.

> Make sure you don’t leave this on the default “My Project” selection. Make sure you change it to MedicareProject — otherwise you will be setting up the APIs and authentication for the wrong project. This is an easy mistake to make.

- 6. After you have selected MedicareProject, click on the “+” button near the top to enable the BigQuery API.
- 7. When the API selection screen comes up, search for BigQuery and select the BigQuery API. Then click Enable.
- 8. Now to get our authentication credentials. In the left-hand menu, choose Credentials. A screen like the one in Figure 3-2 comes up.
- 9. Select the BigQuery API and then click the No, I'm Not Using Them option in the Are You Planning to Use This API with the App Engine or Compute Engine? section.

![](img/dcee1ad8be3cf272156328b546ca6285_473_0.png)

FIGURE 3-2: First credential screen.

- 10. Click the What Credentials Do I Need? button to get to our last screen, as shown in Figure 3-3.
- 11. Type MedicareProject into the Service Account Name textbox and then select Project > Owner in the Role menu.
- 12. Leave the JSON radio button selected and click Continue. A message appears saying that the service account and key has been created. A file called something similar to "MedicareProject-1223xxxx4413.json" is downloaded to your computer.
- 13. Copy that downloaded file into the directory that you will be building your Python program file in.

Now let's move on to our first example.

![](img/dcee1ad8be3cf272156328b546ca6285_474_0.png)

FIGURE 3-3: Second credential screen.

## The first big-data code

This program reads one of the public data Medicare datasets and grabs some data for analysis. There are several dozen datasets available now and there will be more and more available with time. We start by using the inpatient_charges_2015 dataset. We use a SQL query to select the information from the dataset that we want to look at and eventually analyze. (Check out the nearby sidebar, “Learning SQL,” to see where to learn about SQL if you are not already familiar with this ubiquitous query language.)

Table 3-1 shows all the columns in the inpatient_charges_2015 dataset.

### TABLE 3-1 Columns, Types, and Descriptions of the inpatient_charges_2015 Dataset

| Column | Type | Description |
| :--- | :--- | :--- |
| provider_id | STRING | The CMS certification number (CCN) of the provider billing for outpatient hospital services. |
| provider_name | STRING | The name of the provider. |
| provider_street_address | STRING | The street address in which the provider is physically located. |
| provider_city | STRING | The city in which the provider is physically located. |
| provider_state | STRING | The state in which the provider is physically located. |
| provider_zipcode | INTEGER | The zip code in which the provider is physically located. |
| drg_definition | STRING | The code and description identifying the MS-DRG. MS-DRGs are a classification system that groups similar clinical conditions (diagnoses) and the procedures furnished by the hospital during the stay. |
| hospital_referral_region_description | STRING | The hospital referral region (HRR) in which the provider is physically located. |
| total_discharges | INTEGER | The number of discharges billed by the provider for inpatient hospital services. |
| average_covered_charges | FLOAT | The provider's average charge for services covered by Medicare for all discharges in the MS-DRG. These will vary from hospital to hospital because of differences in hospital charge structures. |
| average_total_payments | FLOAT | The average total payments to all providers for the MS-DRG including the MS-DRG amount, teaching, disproportionate share, capital, and outlier payments for all cases. Also included in these average total payments are co-payment and deductible amounts that the patient is responsible for and any additional payments by third parties for coordination of benefits. |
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
