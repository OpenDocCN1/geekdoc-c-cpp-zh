a Health domain. One can see in Figure 7 that the entities denoting the concepts of patient clinical care are Exams, Prescription, History, Evolution and Clinical_Information. The importance of having modeling constructors that represent such concepts is justified by the following aspects: firstly, it helps in the understanding of how to identify and classify EHR clinical information, and secondly, each instance of a clinical care entity represents a potential archetype that may be reused.

# 5 Conclusions

This paper proposed a novel conceptual data model, named ArcheER, based on archetypes and dual modeling. The benefits of using dual modeling constructors in the conceptual modeling of health information systems have not been studied so far. The modeling constructors that compose ArcheER and the modeling technique selected for diagrammatic representation were chosen from openEHR specifications. ArcheER is an extension of the EHR data model because this model has been recognized in literature as a simple and efficient approach for the elicitation of data requirements, providing the abstraction required for representing the concepts of archetypes through its graphical notation. As main contributions, we highlight a reduction in the representation of redundant entities and a gain concerning the modeling of entities characterizing knowledge. Also, a CASE modeling tool based on ArcheER was presented and a set of OCL constraints was specified, illustrating how the ArcheER model provides uniqueness to the EHR. The specification of semi-automatic generation of archetypes in ADL from the data requirements modeled by an ArcheER conceptual schema is a possibility for future research.

# Acknowledgment

This work was partially supported by Fundação de Amparo à Ciência e Tecnologia do Estado de Pernambuco (FACEPE), under the grants APQ-0173-1.03/15 and IBGPG-0809-10/13.

# 6 References

+   [1] Elmasri R, Navathe S. B. “Fundamentals of Database Systems”. Addison-Wesley, 6th ed, 2011.

+   [2] Marco E, Thomas A. Jorg, R. Asuman D, Gokce L. “A Survey and Analysis of Electronic Healthcare Record Standards”. ACM Computing Surveys, pp. 277–315, 2005.

+   [3] Mu-Hsing K, Tony S, Andre W.K, Elizabeth M.B, Daniel K.G. “Health big data analytics: current perspectives, challenges and potential solutions”. Int. J. Big Data Intelligence, pp.114-126, 2014.

+   [4] Späth M. B, Grimson J. “Applying the archetype approach to the database of a biobank information management system”. International Journal of Medical Informatics, pp. 1-22, 2010.

+   [5] Chen R, Klein G. O, Sundvall E, Karlsson D, Åhlfeldt H. “Archetype-based conversion of EHR content models: pilot experience with a regional EHR system”. BMC Medical Informatics and Decision Making, pp. 9-33, 2009.

+   [6] Garde S, Hovenga E, Buck J, Knaup P. “Expressing clinical data sets with openEHR archetypes: A solid basis for ubiquitous computing”. International Journal of Medical Informatics, pp.334–341, 2007.

+   [7] Lezcano L, Miguel A. S. Rodriguez S. C. “Integrating reasoning and clinical archetypes using OWL ontologies and SWRL rules”. Journal of Biomedical Informatics, pp. 1-11, 2010.

+   [8] Oriol X, Teniente E, Tort A. “Fixing Up Non-executable Operations in UML/OCL Conceptual Schemas”. In: LNCS. Vol.8824, pp. 253-496, 2014.

+   [9] Dinu V, Nadkarri P. “Guidelines for the Effective Use of Entity-Attribute-Value Modeling for Biomedical Databases”. International Journal of Medical Informatics, pp. 769-779, 2007.

+   [10] Bernstein K, Bruun R. M, Vingtoft S, Andersen S. K, and Nohr C. “Modelling and implementing electronic health records in Denmark”. International Journal of Medical Informatic, pp. 213-220, 2005.

+   [11] Jeffrey A. L, Jeffrey L. S, Blackford M. “Method of Health Electronic Record Documentation and quality of primary care”. J Am Med Inform Assoc, pp.1019-1024, 2012.

+   [12] Georg D, Judith C, and Christoph R. “Towards plug-and-play integration of archetypes into legacy electronic health record systems: the ArchiMed experience”. BMC Medical Informatics and Decision Making, pp.1-12, 2013.

+   [13] Bernd B, “Advances and Secure Architectural EHR Approaches”. International Journal of Medical informatics, pp.185-190, 2006.

+   [14] Martinez C. C, Menárguez T. M, Fernández B. J. T, Maldonado J. A. “A model-driven approach for representing clinical archetypes for Semantic Web environments”. Journal of Biomedical Informatics, pp.150-164, 2009.

+   [15] Buck J, Garde S, Kohl C. D, Knaup G. P. “Towards a comprehensive electronic patient record to support an innovative individual care concept for premature infants using the openEHR approach”. International Journal of Medical Informatics, pp.521-531, 2009.

+   [16] Arlow J, Neustadt I. “UML 2 and the Unified Process: Practical Object-Oriented Analysis and Design”. Addison-Wesley, 2nd ed, 2005.