
| Variable | Category | Green | Yellow | Red |
| :--- | :--- | :--- | :--- | :--- |
| SAEs per PatientWeek | Adverse Events | ≤5% or less than median value of all sites | >5% and ≤15% more or less than median value of all sites | >15% more or less than median value of all sites |
| Average Queries per Randomized Subject* | Manually Entered | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| Queries per PatientWeek | Manually Entered | ≤5% more or less than median value of all sites | >5% and ≤15% more or less than median value of all sites with at least 2 queries per PatientWeek | >15% more or less than median value of all sites with at least 2 queries per PatientWeek |
| Average Overdue Queries per Randomized Subject* | Manually Entered | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| Overdue Queries per PatientWeek | Manually Entered | ≤5% more or less than median value of all sites | >5% and ≤15% more or less than median value of all sites with at least 2 overdue queries per PatientWeek | >15% more or less than median value of all sites with at least 2 overdue queries per PatientWeek |
| Average Missing Pages per Randomized Subject* | Manually Entered | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| Missing Pages per PatientWeek | Manually Entered | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| Average Computed Deviations per Randomized Subject* | Manually Entered | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| Computed Deviations per PatientWeek | Manually Entered | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| Query Response Time | Manually Entered | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| CRF Entry Response Time | Manually Entered | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| Overall Risk Indicator | Overall | ≤15% more than median value of all sites | >15% and ≤30% more than median value of all sites | >30% more than median value of all sites |
| Overall Risk Indicator Adverse Events | Overall | ≤15% more or less than median value of all sites | >15% and ≤30% more or less than median value of all sites | >30% more or less than median value of all sites |
| Overall Risk Indicator Disposition | Overall | ≤15% more than median value of all sites | >15% and ≤30% more than median value of all sites | >30% more than median value of all sites |
| Overall Risk Indicator Enrollment | Overall | ≤15% more than median value of all sites | >15% and ≤30% more than median value of all sites | >30% more than median value of all sites |
| Overall Risk Indicator Manually Entered | Overall | ≤15% more than median value of all sites | >15% and ≤30% more than median value of all sites | >30% more than median value of all sites |

Note: * Denotes variables that do not contribute to overall risk indicators.

## 2.2.4 Default Actions

While the criteria for risk thresholds to determine moderate or severe risk are important, the actions of the study team to either reduce or resolve risk are as important. These actions include, but are by no means limited to, calling the site, visiting the site to review procedures or source documents, reviewing additional data remotely or in greater detail, providing additional training, and assessing study resources and/or policies. The detail of such actions should be specified in the Integrated Quality Risk Management Plan (IQRMP) for moderate and severe levels of risk, as well as the expected outcome of any intervention. Section 8.1.4 of the Companion Guide to Risk Indicators of the TransCelerate Position Paper describes these actions in greater detail.

JMP Clinical specifies default actions for moderate (yellow) or severe (red) risk thresholds for a subset of the available risk indicators (Table 2.6 on page 48). Users are free to modify or add definitions to meet the criteria stated within the iQRMP and any modifications to these criteria stated within the study protocol or study-specific quality plan. Section 3.2.4 describes how to modify these criteria using Define Risk Threshold Data Set.

Table 2.6 Default Actions

| Variable | Yellow | Red |
|---|---|---|
| Missing Informed Consent | | Contact site principal investigator for missing informed consent. |
| Average Overdue Queries per Randomized Subject | Contact site coordinator for overdue queries. | Contact site principal investigator for overdue queries. |
| Overall Risk Indicator | Assess data remotely. Contact site coordinator. | Assess data remotely. Schedule on-site monitor visit. |
| Overall Risk Indicator Adverse Events | Assess data remotely. Contact site principal investigator. | Assess data remotely. Schedule on-site monitor visit. |
| Overall Risk Indicator Disposition | Assess data remotely. Contact site principal investigator. | Assess data remotely. Schedule on-site monitor visit. |
| Overall Risk Indicator Enrollment | Assess site resources. | Assess site resources. Contact site coordinator. |
| Overall Risk Indicator Manually Entered | Assess need for additional staff training. Contact site coordinator. | Schedule on-site monitor visit. |

## 2.3 Geocoding Sites

While a data table of site-level risk indicators is useful for understanding individual site performance, such a presentation fails to consider the role geography and location may play in the collected data and their interpretation. For example, perhaps environmental differences at certain locations lend themselves to an increased incidence of certain safety issues. Sites within certain areas may have received training from a particular vendor, and trial monitors may be responsible for different sites based on their location. Further, countries may have differing standards and regulatory obligations that can impact the findings of an RBM analysis and review. These details are important for understanding why the risk may be elevated at certain sites, particularly if such patterns are seen across multiple clinical trials. Since DM.COUNTRY is a required variable for SDTM, it is rather straightforward to provide risk indicators at the country level, as well as geographic maps colored to highlight the risk of all sites within.

Pinpointing the exact site location, however, takes a bit of effort from the user. Data detailing the City of the clinical site, as well as the State or Province can be entered into Update Study Risk Data Set and, along with Country, can geocode the location of the site. Geocoding uses the provided geographic information to derive a latitude and longitude, which can be used to plot the site location on a map. The markers detailing the location of the clinical sites can be colored to display the severity of any of the available risk indicators. The aforementioned method works to geocode sites from any location worldwide. For example, in Update Study Risk Data Set, click Geocode Sites. After a brief pause while PROC GEOCODE performs its calculations, the Latitude and Longitude columns in the data table become populated with data (Figure 2.12 on page 50). The site locations are now available to view on a geographic map by selecting Show Map (Figure 2.13 on page 51). Of course, it is critically important to provide the appropriate spellings of geographic locations. Map Geocoding Help opens data tables for U.S. and international cities to assist users in their geocoding endeavors. Though CDISC recommends using International Organization for Standardization (ISO) 3166-1 alpha-3 country codes, ISO country names and alpha-2 codes should work to geocode sites.
