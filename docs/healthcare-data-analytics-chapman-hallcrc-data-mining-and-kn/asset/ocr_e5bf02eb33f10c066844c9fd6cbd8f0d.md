![](bbox=[0.225, 0.065, 0.775, 0.375])

FIGURE 21.17: Example of a biomedical PACS composed of input (left), output, (right) and storage and communication (middle) component. The lines indicate data transfer according to the DICOM standard within a secured intranet (full line) or via the Internet (dashed line).

medical field. However, DICOM is not a standard for clinical workflows and communication with other nonimaging devices in hospitals (e.g., hospital information system, billing, ordering, etc.).

Also, due to the many degrees of freedom with the DICOM standard, the Integrating the Healthcare Enterprise (IHE) initiative was established in 1998 by a consortium of radiologists and information technologists aimed at standardizing the use of the DICOM standard. An IHE integration profile describes a clinical information need or workflow scenario and documents how to use established standards to accomplish it. A group of systems that implement the same integration profile address the need/scenario in a mutually compatible way, which is checked annually with so-called “connections” (interoperability showcases).

# 21.5.2 Archiving

Long-term storage of medical data is legally required in many countries and by many health organizations; medical image archiving is a central task of image management. Since medical images can easily be hundreds of megabytes in sizes for regular imaging modalities, up to terabytes for whole-slide imaging, and they have to be stored for periods of up to ten years, archiving has to be carefully considered [47]. The most important points are long-term readability, compression of the data to save storage space, and the inseparable association of images with patient data. Since the DICOM file format has been developed with long-term storage as one of the applications, it allows for all three: (i) storage with known standards to be used for years to come; (ii) compression of image data; and (iii) storage of patient data along with image data.

A system composed of units for image generation, storage, processing, and distribution, is called picture archiving and communication system (PACS). The PACS server persistently stores image and metadata that is retrieved and communicated to other PACS components (Figure 21.17).

With the rise of personalized health, health information might have to be stored during the lifetime of a person for 70 to 100 years. However, many so-called persistent memory media have a