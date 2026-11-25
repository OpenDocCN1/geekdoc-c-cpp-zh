
Excluding these two main legitimate reasons for not making replication materials publicly available, we should be suspect of researchers not willing to make materials publicly open. Further, social science journals should all move to having open data depositories. Not only will it help increase transparency and integrity in research, but it also helps students to learn data analysis methods and techniques, and develop good research practices.

## OTHER SECONDARY DATA SOURCES

In addition to these established data depositories there are numerous other places where we can find secondary data. As mentioned, researchers often have replication materials on their websites in addition to or instead of putting the data in a depository. Another source of secondary data is governments, international and national organisations, think tanks, and policy research centres. Often data from these other sources does not come in nice, clean pre-packaged dataset formats with accompanying code. But if you are interested in building your own dataset by compiling data from various secondary sources, these sources can be quite useful. Let's look at a few places where we can find such data.

### Government Sources

Depending on the country and the topic we are interested in, we can find data on government websites. The USA has made significant strides in developing open data platforms where researchers and others can find relevant data (https://www.data.gov/). Often the data includes reports designed for public consumption along with the raw data in various types of data formats. The nice thing about the US government open data site is that it is continually being improved, making it more user-friendly and easier to navigate. The UK has also moved towards having more and more open data that is housed in a central location (https://data.gov.uk/). The UK site is similar to the US site, but is clunkier and one can encounter a number of errors when attempting to download datasets.

- European Union Open Data Portal: https://data.europa.eu/euodp/en/data/
- Canada: http://open.canada.ca/en/open-data
- Australia: http://data.gov.au/
- New Zealand: https://www.data.govt.nz/

One just needs to google to find whether and where other governments have open data websites.

### Governmental and Non-governmental Organisations

Many international organisations have their own data related to their field or topic of interest. As can be gathered from the previous subsection, governmental organisations may have their data centralised on an open government data site. We can find non-governmental data on the organisations' websites. Some of the most commonly used in social science are:

- Central Intelligence Agency's World Factbook: https://www.cia.gov/library/publications/the-world-factbook/
- International Monetary Fund: http://www.imf.org/en/Data
- United Nations: http://data.un.org/
- World Bank: http://data.worldbank.org/
- World Health Organization: http://www.who.int/gho/database/en/

As with government data websites, the ease of use and helpfulness vary by organisation and what topic we are studying.

### Survey Research Firms

There are a number of survey research firms around the world that study social science questions. Most are purely commercial enterprises, where businesses, governments, and researchers commission surveys to be conducted by the firms. In those situations, the raw data is proprietary and is not publicly available; however, the survey firm might include a brief, general report on the findings on its website. Depending on our research topics, this might serve our purposes well – for example, if we are studying aggregate trends, such as approval of the US president and Congress, we only need the overall numbers and we do not need the raw data that the firm collected to produce the numbers. If we want access to the raw data collected by survey research firms we are mostly out of luck.

The one notable exception is the Pew Research Center in the USA (http://www.pewresearch.org/). Pew is a non-partisan think tank funded by charitable contributions, and thus does not rely on outside customers to keep it afloat. Pew conducts research, mainly survey-based, on a wide range of social and political topics, though normally pertaining to the USA, and publishes reports based on its findings. Most importantly, we can download the raw data from most of Pew's surveys typically after a six-month or one-year data embargo. To download the data, we do need to fill out a basic information sheet and agree to some conditions, but this is just a formality.

### Google Data

One last place of note for obtaining secondary data is Google Data (https://www.google.com/publicdata/directory). Google Data is basically more about playing around with data on the website than a data depository, but it can be a useful starting point. Google Data also has the tendency to get uss in variables
- Subset data
- Understand how to save new datasets

### HOW TO READ IN DATA

Reading in data should not be a challenge or hurdle for us to overcome. However, the process is not as straightforward as we would like, particularly when we first encounter the task. There are a variety of different ways of getting data into R and every researcher has their preferred way. We will consider three different ways: reading in from our working directory, using an interactive window (file.choose()); and using RStudio's built-in option. My personal preference is to read in data from a working directory so I know that everything is located in the same folder, particularly since, when writing papers and reports, we often need to create and save graphics into a folder.

### Reading in Data from Working Directory

In Chapter 2, we discussed how to set our working directory.

```
setwd("C:/QSSD/Chapter 4 – Data Management/")
getwd()
[1] "C:/QSSD/Chapter 4 – Data Management"
```
