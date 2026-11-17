

![](img/50a51346ec471db6f667fc996890a01c_52_0.png)

图 2.1：EHR 的各种组成部分。

are stored with different units (e.g., kilograms, grams, and pounds for weight; centimeters, meters, inches, and feet for height).

Vital signs are the indicators of a patient's general physical condition. It includes pulse, respiratory rate, blood pressure, body temperature, body mass index (BMI), etc. A typical EHR system must provide the option to accommodate these kinds of variables.

### 2.3.3 Radiology System Components

In hospital radiology departments, radiology information systems (RIS) are used for managing medical imagery and associated data. RIS is the core database to store, manipulate, and distribute patient radiological data. It uses Current Procedural Terminology (CPT) or International Classification of Diseases (ICD) coding systems to identify procedures and resources. Generally, an RIS consists of patient tracking, scheduling, result reporting, and image tracking capabilities. RIS is usually used along with a picture archiving communications system (PACS), which is a medical technology for providing economical storage and convenient access to the digital images. An RIS can generate an entire patient’s imagery history and statistical reports for patients or procedures. Although many hospitals are using RIS, it may or may not be integrated with the central EHR system.

### 2.3.4 Pharmacy System Components

In hospitals and clinics, the pharmacy department’s responsibility is to maintain the inventory, prescription management, billing, and dispensing medications. The pharmacy component in EHR will hold the complete medication history of a patient such as drug name, dosage, route, quantity, frequency, start and stop date, prescribed by, allergic reaction to medications, source of medication, etc. Pharmacists serve an important public health role by administering immunizations and must have the capabilities to document these services and share this information with other healthcare providers and public health organizations. They assure safe and effective medication and supporting patient-centered care. Pharmacies are highly automated in large hospitals. Again, it may be independent of central EHRs. The Food and Drug Administration (FDA) requires all the drugs to be registered and reported using a National Drug Code (NDC). Coding systems used are NDC, SNOMED, and RxNorm.

### 2.3.5 Computerized Physician Order Entry (CPOE)

Computerized Physician Order Entry (CPOE) is a very important part of EHRs. It is a system that allows a medical practitioner to enter medical orders and instructions for the treatment of a patient. For example, a doctor can electronically order services to a laboratory, pharmacy, and radiology services through CPOE. Then it gets propagated over a network to the person responsible for carrying out these orders. As a digital system, CPOE has the potential to reduce medication-related errors. It is possible to add intelligent rules for checking allergies, contraindications, and other alerts. The primary advantages of CPOE are the following: overcomes the issue of illegibility, fewer errors associated with ordering drugs with similar names, more easily integrated with decision support systems, easily linked to drug-drug interaction warning, more likely to identify the prescribing physician, able to link the adverse drug event (ADE) reporting systems, able to avoid medication errors like trailing zeros, create data that is available for analysis, point out treatment and drug of choice, reduce under- and overprescribing, and finally, the prescriptions can reach the pharmacy quicker. While ordering, a professional can view the medical history, current status report from a different module, and evidence-based clinical guidelines. Thus, CPOE can help in patient-centered clinical decision support.

If used properly, CPOE decreases delay in order completion, reduces errors related to handwriting or transcriptions, allows order entry at point-of-care or off-site, provides error checking for duplicate or incorrect doses or tests, and simplifies inventory and posting of charges. Studies have shown that CPOE can contribute to shortened length of stay and reduction of cost [8]. There are some risks involved of adopting CPOE as well. It may slow down interpersonal communication in an emergency situation. If each group of professionals (e.g., physicians and nurses) works alone in their workstations, it may create ambiguity about the instructions. These factors led an increase in mortality rate by 2.8%–6.5% in the Children’s Hospital of Pittsburgh’s Pediatric ICU when a CPOE system was introduced [8]. Frequent alerts and warnings may also interrupt workflow. The adaptation rate of CPOE is slow. It may be partly due to physicians’ doubt about the value of CPOE and clinical decision support.

### 2.3.6 Clinical Documentation

A clinical document contains the information related to the care and services provided to the patient. It increases the value of EHR by allowing electronic capture of clinical reports, patient assessments, and progress reports. A clinical document may include [9]

- Physician, nurse, and other clinician notes
- Relevant dates and times associated with the document
- The performers of the care described
- Flow sheets (vital signs, input and output, and problems lists)
- Perioperative notes
- Discharge summaries
- Transcription document management
- Medical records abstracts
- Advance directives or living wills
- Durable powers of attorney for healthcare decisions
- Consents (procedural)
- Medical record/chart tracking
- Release of information (including authorizations)
- Staff credentialing/staff qualification and appointments documentations
- Chart deficiency tracking
- Utilization management
- The intended recipient of the information and the time the document was written
- The sources of information contained within the document

Clinical documents are important because documentation is critical for patient care, serves as a legal document, quality reviews, and validates the patient care provided. Well-documented medical records reduce the re-work of claims processing, compliance with CMS (Centers for Medicare and Medicaid Services), Tricare and other payer’s regulations and guidelines, and finally impacts coding, billing, and reimbursement. A clinical document is intended for better communication with the providers. It helps physicians to demonstrate accountability and may ensure quality care provided to the patient. A clinical document needs to be patient centered, accurate, complete, concise, and timely to serve these purposes.

The clinical document architecture (CDA) [10] is an XML-based electronic standard developed by the Health Level Seven International (HL7) to define the structure. It can be both read by human eyes and processed by automatic software.

## 2.4 Coding Systems

Standards play an important role in enhancing the interoperability of health information systems and the purposeful use of EHR systems. Collecting and storing information following standard coding systems provide better and accurate analysis of the data, seamless exchange of information, improved workflow, and reduced ambiguity. A complete healthcare system is complex and requires various EHR products. Different vendors have implemented standards in their own way. This practice has resulted in a significant variation in the coding practices and implemented methods for which systems cannot interoperate. To create an interoperable EHR, standardization is critical in the following four major areas:

- Applications interaction with the users
- System communication with each other
- Information processing and management
- Consumer device integration with other systems and application

Interoperability between the different EHR systems is a crucial requirement in the “meaningful use of certified EHR technology” to receive incentives. That is why conforming to a standard coding system is very important. In a practical EHR, we need standards for

- Clinical vocabularies
- Healthcare message exchanges
- EHR ontologies

There are three organizations mainly responsible for developing the related standards: Health Level Seven (HL7), Comite Europeen de Normalisation-Technical Committee (CEN-TC), and the American Society for Testing and Materials (ASTM). HL7 develops healthcare-related standards that are widely used in North America. CEN-TC is a prominent standard developing organization working in 19 member states in Europe. Both HL7 and CEN-TC collaborate with ASTM. Along with the standards developed by these organizations, EHR systems must comply with the Health Insurance Portability and Accountability (HIPAA) Act [11] to conserve the security and privacy of patient information.

### 2.4.1 International Classification of Diseases (ICD)

ICD stands for International Classification of Diseases, which is the United Nations-sponsored World Health Organization’s (WHO) official coding standard for diseases, diagnoses, health management, and clinical purposes [12]. It first appeared as the International List of Causes of Death in 1893, adopted by the International Statistical Institute. Since then it has been revised according to advancements in medical science and healthcare. Since the creation of WHO in 1948, WHO has maintained ICD. WHO published ICD-6 in 1949, and it was the first coding system in which morbidity was incorporated [13]. It also included mental disorders for the first time. The U.S. Public Health Services issued International Classification of Diseases, Adapted for Indexing Hospitals Records and Operation Classification (ICDA) in 1959. It was revised regularly and used to classify diseases and mortality until WHO published the ninth revision of ICD.

The 1967 WHO Nomenclature Regulations specified that the member nations should use the most recent ICD version for mortality and morbidity statistics. Along with the storage and retrieval

