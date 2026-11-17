

## 2.4.2 Current Procedural Terminology (CPT)

Current Procedural Terminology (CPT) is a set of medical codes developed, maintained, and copyrighted by the American Medical Association (AMA). CPT codes are a list of descriptive terms, guidelines, and identifying codes of medical, surgical and diagnostic services designed to provide uniform communication language among physicians, coders, patients, accreditation organizations, and payers for administrative, financial, and analytic purposes.

It was first created by the AMA in 1966. The first edition contained mainly surgical codes. A significant development took place for the second edition, which was published in 1970. The second edition contained 5 digits instead of 4 digits, and it included lab procedures. In 1983, the Health Care Financing Administration (HCFA), which is now known as the Centers for Medicare and Medicaid Services (CMS), merged its own Common Procedure Coding System (HCPCS) with CPT and mandated CPT would be used for all Medicare billing. Every year the new version is released in October. The Healthcare Common Procedures Coding System (HCPCS, often pronounced as “hick picks”) is another set of codes developed by AMA based on CPT. Although the CPT coding system is similar to ICD-9 and ICD-10, it describes the treatment and diagnostic services provided while ICD codes describe the condition or the disease being treated. CPT is used only in inpatient settings.

## 2.4.3 Systematized Nomenclature of Medicine Clinical Terms (SNOMED-CT)

Systematized Nomenclature of Medicine Clinical Terms (SNOMED-CT) is a comprehensive, computer-processable, multilingual clinical and healthcare terminology, originally created by the College of American Pathologists (CAP). SNOMED was started as Systematized Nomenclature of Pathology (SNOP) in 1965 [21]. It was enhanced further and SNOMED was created in 1974. It had two major revisions in 1979 and 1993. In 1999, SNOMED-CT was created by the merger of SNOMED Reference Terminology (SNOMED-RT) developed by the CAP and Clinical Terms Version 3 (CTV3) developed by the National Health Services of the United Kingdom. This merged version was first released in 2002. SNOMED-RT had a vast coverage of medical specialties with over 12,000 concepts. It was designed for the retrieval and aggregation of healthcare information produced by multiple organizations or professionals. The strong suit of CTV3 was its coverage of terminologies for general practice. With more than 200,000 concepts, it was used to store primary care encounter information and patient-based records [22]. Currently SNOMED has more than 311,000 concepts with logic-based definitions organized into a hierarchy. In July 2003, the National Library of Medicine (NLM) on behalf of the U.S. Department of Health and Human Services signed a contract with CAP to make SNOMED-CT available for users. Since April 2007, it has been owned, maintained, and distributed by a newly formed Denmark-based nonprofit organization named International Health Terminology Standards Development Organisation (IHTSDO) [9]. CAP collaborates with IHTSDO and continues to provide support for SNOMED-CT operations. More than 50 countries use SNOMED-CT.

SNOMED-CT is a valuable part of EHR. Its main purpose is to encode medical and healthcare-related concepts and support recording of data. It provides a consistent way to store, index, retrieve, and aggregate clinical data across different sites. It also helps to organize data in a more meaningful way and reduce the variability of the data collection and management process. Its extensive coverage includes clinical findings, symptoms, diagnoses, procedures, body structures, organisms and other etiologies, substances, pharmaceuticals, devices, and specimens [23].

SNOMED-CT has a logical and semantic relationship between concepts. It has a multiaxial hierarchy, which allows different level of details of information. Its extensible design permits the integration of national, local, and vendor specific requirements. It primarily consists of four components.

- Concept Codes: numerical codes to identify terms
- Descriptions: textual descriptions of the concept codes
- Relationships: represents relationships between the concept codes
- Reference Sets: used for grouping concept codes or descriptions. Supports cross mapping to other classification standards.

SNOMED-CT can be mapped to other well-known terminologies like ICD-9-CM, ICD-10, and LOINC. Renowned standards like ANSI, DICOM, HL7, and ISO are supported by it. In a joint project with WHO, it is providing insights for the upcoming ICD-11.

SNOMED-CT has some fundamental differences from ICD. It is mainly a terminology system while ICD is a classification system. SNOMED-CT is designed to encode and represent data for clinical purposes [24]. Information coded with ICD is used for statistical analysis, epidemiology, reimbursement, and resource allocation. SNOMED-CT facilitates the information input into the EHR and provides standardization for primary data purposes while ICD codes enable retrieval for secondary data purposes.

## 2.4.4 Logical Observation Identifiers Names and Codes (LOINC)

Logical Observation Identifiers Names and Codes (LOINC) is a universal code system for identifying laboratory observations and clinical test results. In response to the demand for electronic clinical data, it was created in 1994 by Regenstrief Institute Inc., an Indianapolis-based nonprofit research organization affiliated with Indiana University. It was originally called Laboratory Observations, Identifiers, Names, and Codes and the development was sponsored by NLM and other government and private agencies. Original sources of information include the following [25]:

- Silver book for International Union of Pure and Applied Chemistry
- International Federation of Clinical Chemistry
- Textbooks of Pathology
- EuClID (European Clinical Database)
- Expertise and work of the LOINC members

LOINC coding system helps to improve the communication of information. In January 2009, Regenstrief Institute released a Windows operating system-based mapping software called Regenstrief LOINC Mapping Assistant (RELMA) where codes can be searched and local codes can be mapped to a LOINC database. The current version of LOINC is LOINC 2.46 released in December 2013. With more than 600 new users per month, it has 27,000 users from 158 different countries. LOINC vocabulary continues to grow till today.

Each LOINC record represents a single test result. A record consists of six fields [26].

- Component: what is measured and evaluated (e.g., glucose, hemoglobin)
- Kind of property: characteristics of the component that is measured (e.g., mass, length, concentration, volume, time stamp, etc.)
- Time: observation period of the measurement
- System: the specimen or the substance, in context of which the measurement was done (e.g., blood, urine)
- Scale: the measurement scale (e.g., quantitative, nominal, ordinal, or narrative)
- Method (optional): the procedure performed for measurement

Certain parameters and descriptors related to the test are explicitly excluded in LOINC from observation name. They are made as fields of test/observation report message [25]. These fields are

- The instrument used for testing
- Fine details of the sample or the site of collection
- The priority of the test
- Who verified the result
- Size of the sample
- Place of testing

LOINC's overall organization is divided into four categories: laboratory, clinical, attachments, and surveys. The laboratory component is further divided into subcategories such as chemistry, hematology, serology, microbiology (includes parasitology and virology), and toxicology. The clinical attributes are vital signs, hemodynamics, intake/output, EKG, obstetric ultrasound, cardiac echo, urologic imaging, gastrointestinal procedures, pulmonary ventilator management, and other clinical observations [25]. It also contains information about nursing diagnoses and nursing interventions.

## 2.4.5 RxNorm

RxNorm is a drug vocabulary maintained and distributed by the National Library of Medicine [27]. It assigns standard names to the clinical drugs and drug delivery devices available in the United States. It is used as a basis for the capture and presentation of drug-related information in EHRs. In 2001, NLM started to develop RxNorm for modeling clinical drugs in the Unified Medical Language System (UMLS) in consultation with the HL7 vocabulary technical committee and the Veterans Administration [28]. It was developed to standardize the medication terminology that would reduce the missed synonymy in clinical drugs [29]. Additional goals were to facilitate electronic capture of related data, improve interoperability by supporting information exchange across platforms and systems, develop clinical decision support, and provide opportunity for research. RxNorm follows a standard for naming drugs. The normalized name of a drug include the following components [28]:

- IN: Ingredient of the drug.
- DF: Dose form of the drug.
- SCDC: Semantic clinical drug component. It represents the ingredients and strength.
- SCDF: Semantic clinical drug form. It represents the ingredient and dose form.
- SCD: Semantic clinical drug. It represents the ingredient, strength, and dose form.
- BN: Brand name. This is the formal name for a group of drugs containing a specific active ingredient.
- SDBC: Semantic branded drug component. It represents the branded ingredient and strength.
- SBDF: Semantic branded drug form. It represents the branded ingredient and dose form.
- SDB: Semantic branded drug. It represents the branded ingredient, strength, and dose form.

