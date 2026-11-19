development platform, the application code can be automatically generated based on the composition logic and the constituent services.

+   7. The code of certain services found through a broker could reside in a remote site (e.g., in the service provider’s site). SOAP calls can be used for accessing the services remotely.

+   8. The service agents in the service provider directly communicate with the application and deliver service results.

# 6.2.3 Service-oriented system engineering

Service-oriented computing uses services discovered over the Internet to compose applications. The trustworthiness of the discovered services, as well as the availability of remote servers and the connectivity to the Internet, are much bigger issues than those developed in the same house. Thus, SOSE techniques will play a bigger role in ensuring the trustworthiness of the discovered services.

Because SOC software is developed by three independent yet collaborative parties, SOSE will be different from the traditional software engineering. Table 6.2 lists typical SOSE techniques in the development phases of SOC software. Because the development process is collaborative, many of the SOSE techniques are collaborative too. For example, test cases may be contributed in a collaborative manner by all three parties. The service provider can provide sample unit test cases for the service broker and service requestors to reuse. The service broker can provide its own test cases via a specification-based test case generation tool, and the broker may even make the tool available for all the parties. The application builder can use the sample test cases provided by the service broker, and also contribute its own application test cases.

While the basic engineering principles remain the same, the way they are applied will be different in the SOC paradigm. Specifically, most engineering tasks will be done on the fly at runtime in a collaborative manner. Because systems will be composed at runtime using existing services, many engineering tasks need to be performed without complete information and with significant information available just in time before application. In this way, SOSE in some ways may be drastically different from traditional engineering where engineers have complete information about the system requirements and thorough analyses can be performed even before system design is started.

| Development phase | SOSE techniques |
| :--- | :--- |
| Collaborative specification & modeling | Service specification languages, model-driving architecture, ontology engineering, and policy specification |
| Collaborative verification | Dynamic completeness and consistency checking, dynamic model checking, and dynamic simulation |
| Collaborative design | Ontology engineering, dynamic reconfiguration, dynamic composition and recomposition, dynamic dependability (reliability, security, vulnerability, safety) design |
| Collaborative implementation | Automatic system composition and code generation |
| Collaborative validation | Dynamic specification-based test generation, group testing, remote testing, monitoring, and dynamic policy enforcement |
| Collaborative run-time evaluation | Dynamic data collection and profiling, data mining, reasoning, dependability (reliability, security, vulnerability, etc.) evaluation |
| Collaborative operation and maintenance | Dynamic reconfiguration and recomposition, dynamic reverification and revalidation |

Table 6.2. Different SOSE techniques.