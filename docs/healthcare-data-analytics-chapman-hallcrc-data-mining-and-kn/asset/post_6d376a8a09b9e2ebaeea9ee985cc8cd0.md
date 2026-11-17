
![](img/50a51346ec471db6f667fc996890a01c_119_0.png)

FIGURE 4.1: The sensor data mining process.

- Contextual sensors: These sensors are embedded in the environment around the user to measure different contextual properties. Examples include motion detection sensors, audio and video sensors, temperature sensors, weather sensors, etc.

## 4.2.2 Challenges in Mining Medical Informatics Sensor Data

As with standard data mining procedures [7] [8], healthcare mining is typically performed in five stages:

- 1. Data Acquisition: This includes operations involved in collecting data from external sensor data sources.

- 2. Data Preprocessing: This includes operations applied to the data to prepare it for further analysis. Typical preprocessing operations include data cleaning to filter out noisy data elements, data interpretation to cope with missing values, data normalization to cope with heterogeneous sources, temporal alignment, and data formatting.

- 3. Data Transformation: This includes operations for representing the data appropriately and selecting specific features from this representation. This stage is often called feature extraction and selection.

- 4. Modeling: This stage, also called mining applies knowledge discovery algorithms to identify patterns in the data. Modeling problems can be classified into six broad categories: (1) anomaly detection to identify statistically deviant data, (2) association rules to find dependencies and correlations in the data, (3) clustering models to group data elements according to various notions of similarity, (4) classification models to group data elements into predefined classes, (5) regression models to fit mathematical functions to data, and (6) summarization models to summarize or compress data into interesting pieces of information.

- 5. Evaluation: This stage includes operations for evaluation and interpretation of the results of the modeling process.

There are several analytical challenges associated with each of these stages – specific to healthcare mining – that are listed in Table 4.1.

| (I) Acquisition | (II) Pre-processing |
|---|---|
| lack of data standards | data formatting |
| lack of data protocols | data normalization |
| data privacy | data synchronization |
| (III) Transformation | (IV) Modeling |
| physiological feature extraction | sequential mining |
| feature time scales | distributed mining |
| unstructured data | privacy preserving modeling |
| | obtaining ground truth |
| | exploration-exploitation trade-offs |
| (V) Evaluation and Interpretation | |
| Model expressiveness | |
| Process and data provenance | |

We present these analytical challenges in more detail in the rest of this chapter.

## 4.3 Challenges in Healthcare Data Analysis

Despite several standardization efforts, medical sensor manufacturers tend to design proprietary data models and protocols to externalize sensed signals. In healthcare, standard bodies like HL7 [9] and the Continua Health Alliance [10] address data modeling issues while several IEEE standard protocols address device interoperability issues [11]. However, there is a lack of incentives for sensor data manufacturers to adhere to these standards. With this lack of adherence to standards, mining medical sensor data across multiple data sources involves several nontrivial engineering challenges, and the design of custom solutions specific to each sensor data mining application.

Another key challenge in the acquisition process is related to the protection of user privacy. In the United States, the Health Insurance Portability and Accountability Act (HIPAA) defines regulations on access to health data. By law, data mining applications that leverage this data must comply with these regulations. Data de-identification and de-anonymization techniques are often required to comply with HIPAA. Privacy preserving data mining techniques [12], [13] may also be used to extract information from sensor data while preserving the anonymity of the data.

### 4.3.1 Acquisition Challenges

As discussed earlier, there are four different classes of sensors that generate and collect healthcare relevant information. In a clinical setting such as the ICU, these include different types of physiological sensors (e.g., ECG sensors, SpO2, Temperature sensors), contextual sensors (e.g., RFID sensors linked with care providers, video and cameras) and human sensors (e.g., care-provider notes, entries in the Electronic Medical Records). More recently, with the emergence of wearable devices, and network connectivity, additional information is provided (even in nonclinical settings) by activity sensors (e.g., wearable devices such as cell phones) and completely nontraditional sources of information (e.g., community discussions in healthcare-related sites, aggregated views of user searches, etc.).

Acquiring and integrating this data is nontrivial because of the inherent heterogeneity and lack of standards and protocols. Physiological sensor manufacturers have mostly designed proprietary data models and protocols to externally sensed signals, despite the efforts of standard bodies like HL7 [9] and the Continua Health Alliance [10] to address data modeling issues, and IEEE standard protocols to address device interoperability issues [11]. Additionally, there is little standardization or interoperability studies of contextual and activity sensors, and data from healthcare providers is captured poorly, often requiring manual entry and transcription – all making the data acquisition task extremely complex. This has led to the emergence of data aggregators [121, 122, 123, 124] in ICU and EHRs for general clinical settings, however these aggregator solutions operate only on a narrow set of sources, and often do not interoperate with each other. Hence, mining medical sensor data across multiple data sources has involved several nontrivial engineering challenges, and the design of custom solutions specific to each sensor data mining application.

These acquisition challenges are compounded by the need to provide privacy protection for this often very sensitive personal information. This includes conforming with regulations such as the Health Insurance Portability and Accountability Act (HIPAA) and providing appropriate controls with mechanisms for authentication, authorization, anonymization, and data de-identification. This also requires the design of privacy preserving data mining and analysis techniques [12, 13]. There are also several open, unresolved questions related to the privacy protection of data generated using nontraditional, contextual, and activity sensors.

### 4.3.2 Preprocessing Challenges

Data in the real world is inherently noisy. The preprocessing stage needs to address this problem with sophisticated data filtering, sampling, interpolation, and summarization techniques (such as sketches, descriptive statistics to minimize the effects of noise). The preprocessing also needs to account for the heterogeneity of data, and the lack of standards adoption by medical sensor manufacturers. Indeed, data generated in different formats needs to be syntactically aligned and synchronized before any analysis can take place. Sensors report data with timestamps based on their internal clocks. Given that clocks across sensors are often not synchronized, aligning the data across sensors can be quite challenging. In addition, sensors may report data at different rates. For instance while the ECG signal is generated at several 100s of Hz, the EMR may only be updated hourly. Aligning these datasets requires a careful design of strategies. These preprocessing techniques need to handle different types of structured data such as transactions, numeric measurements, and completely unstructured data such as text and images, often jointly. It is critical that the preprocessing of these sources retains the appropriate correlation structures across sources, so that meaningful and subtle indicators of patient health can be detected.

Furthermore, a semantic normalization is often required to cope with differences in the sensing process. As an illustration, a daily reported heart rate measure may correspond to a daily average heart rate in some cases, while in other cases it may represent a heart rate average measured every morning when the subject wakes up. Comparing these values in a data mining application can yield incorrect conclusions, especially if they are not semantically distinguished. All of these issues make the preprocessing task very complex.
