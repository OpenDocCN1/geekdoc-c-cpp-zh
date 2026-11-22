VARMAX, which includes some facilities for model selection that make Box-Jenkins modeling easy, is a fairly new procedure designed for much more advanced analyses of multivariate time series. The discussion of it here is in no way a comprehensive description. Other procedures for time series analysis are PROC ARIMA and PROC AUTOREG, which are thoroughly discussed by Brocklebank and Dickey (2003).

# 1.5 References for Data Used in this Book

This section presents brief references to the series that are used in the various examples in this book. All series are downloaded at some point and later revisions of the series are not incorporated in the examples. The focus is on applications and not on specific conclusions about the series and their impact. They are analyzed without any political or economic viewpoints to ensure that the presentation is neutral and purely technical.

Time series examples soon become by nature obsolete. Even forecasting experiments where more recent observations are compared with forecasts begin to seem like historical exercises after a while. Keeping this in mind, forecasts in this book are in no way suggested to be the future realizations of the time series.

The series are available at the author's web page (http://support.sas.com/publishing/authors/millhoj.html). The series are used as a member of the library SASTS (for SAS Time Series) in all code in this book.

In the book, two Danish series are applied.

Danish fertility - Yearly observations

Number for overnight stays at Danish hotels by US citizens - Monthly observations.

Both of the above series are published by the Danish Statistical Office Danmarks Statistik as a part of this institution's database system named Statistikbanken. The web page is located at http://dst.dk/, and the English version of the database home page is http://www.statbank.dk/statbank5a/default.asp?w=1920.

The following time series are also used in this book:

Ice coverage in the Arctic areas - Daily observations

This series is published by NASA. This particular series is available at http://polyna.gsfc.nasa.gov/datasets/Np_29yrs_78-07_area.txt. The last column is the total sea area covered with ice.

The Swiss Business Indicator - Monthly observations

This series is published by OECDC, along with similar series for many other countries. See http://stats.oecd.org/. You can download the actual series from http://stats.oecd.org/Index.aspx?DataSetCode=MEI_CLI#

Unemployment in UK - Monthly observations

This series is published by the Organisation for Economic Co-operation and Development (OECD), along with similar series for many other countries. See http://stats.oecd.org/, where many labor market series, including unemployment series, are published. This particular series is from the database Registered Unemployed and Job Vacancies (MEI).

Volume of US E-Commerce - Quarterly observations

The series is published by the United States Bureau of the Census. It is located at http://www.census.gov/. The specific series is found at http://www.census.gov/retail/index.html#ecommerce. This web page also gives the total retail sales, which is used as the independent variable in a regression-style model in Chapter 12.