
Integer anoParam = Integer.parseInt(ano);
Integer semParam = Integer.parseInt(semestre);
Integer anoDeIngresso = Integer.parseInt(matricula.getAnoIngresso());
Integer semDeIngresso = Integer.parseInt(matricula.getSemestreIngresso());
Integer perfil = (anoParam - anoDeIngresso) * 2
+ (semParam - semDeIngresso) + matricula.getDelta()
- numeroDeTrancamentos - numeroDeAfastamentos;
return perfil;

Fig. 4: Duplicate code for the business rule identified

![](img/c6b1bfa9df48bd78e0ae00d345623c12_155_0.png)

Fig. 5: Source-code similar to business rule identified

public Integer calcularPerfil(String ano, String semestre, Integer numeroDeTrancamentos,
Integer numeroDeAfastamentos, Matricula matricula,
@Default("00") Integer proximoPerfil, @Default("2") Integer fatorAjusteAno) {
Integer anoParam = Integer.parseInt(ano);
Integer semParam = Integer.parseInt(semestre);
Integer anoDeIngresso = Integer.parseInt(matricula.getAnoIngresso());
Integer semDeIngresso = Integer.parseInt(matricula.getSemestreIngresso());
Integer perfil = proximoPerfil + (anoParam - anoDeIngresso) * fatorAjusteAno + (semParam - semDeIngresso) +
matricula.getDelta() - numeroDeTrancamentos - numeroDeAfastamentos);
return perfil;
}

Fig. 6: Refactored source-code and outsourced

MatriculaBean calculo = new MatriculaBean();
proximoPerfil = calculo.calcularPerfil(ano, semestre, numeroDeTrancamentos, numeroDeAfastamentos, matricula, 1, null);

MatriculaBean calculo = new MatriculaBean();
iPerfil = calculo.calcularPerfil(Integer.valueOf(sAno).intValue(), Integer.valueOf(sSem).intValue(),
1, 0, resetInfase.getInt("delta matr"));

Fig. 7: Changing the source-code to use the function

The flexibility of business rules can be classified in some dimensions:

- business rules: increase adaptability towards new lines of business, mergers, acquisitions and opportunities;
- exceptions: easy exception handling, allowing rapid adaptation to new reality of the organization.

For dealing with the flexibility of business rules, there is a need for methods to be used to measure the degree of flexibility. For that reason were extracted and modified from the literature some methods, such as those presented by Kasi, which makes use of three mechanisms: the time, cost, and adaptability [3].

- time: is directly related to the time required to obtain a satisfactory response to the business rule context of change;
- cost: cost is directly linked to the need for implementing the changes and adaptations to be carried out in the business rule;
- adaptability: is directly linked to the ease with which changes are made in the business rule.

According Kasi, by meeting these mechanisms, one can say how flexible is the business rule, since a change can be performed quickly, at low cost and high adaptability. This allows greater efficiency in business rule change of context without the need for additional actions [3].

## 6. Conclusions

This paper presents an approach to support refactoring business rules making them flexible. The proposed approach makes use of jBret tool, which extracts by static analysis, business rules system source code. Furthermore, the approach is based on heuristic that uses software engineering concepts to define which rules will be refactored and how will be performed refactoring.

The approach consists of three activities: Extracting Business Rules, refactor Business Rules and Validate Business Rule. Refactored Business rules become more flexible, so spends less time for the organization fits the new internal requirements or imposed by the market, thereby reducing risks and costs in maintaining the system. The approach helps to increase the useful life of information systems and thus helps to improve the ROI.

The feasibility of the approach was confirmed by the case study applied to a real system in the academic domain, showing success by making flexible the business rules.

This review allowed verifying the scalability of the proposed approach to large information systems, i.e., information systems with more than 100 KLOC.

As future work, will be developed a Domain Specific Language (DSL) to describe the heuristics. Thus, the approach becomes refinable and easily maintained, since it would allow the inclusion and/or exclusion of new rules. Furthermore, the case study will be replicated for systems developed to other platforms or languages in order to compare the results.

## References

- [1] W. v. d. Aalst, a. T. H. B. K. e A. B., Workflow Patterns, Distributed and Parallel Databases., pp. 5-51, 2003.
- [2] T. v. Eijndhoven, M. E. Iacob e M. L. Ponisio, Achieving Business Process Flexibility with Business Rules, in 12th International IEEE Enterprise Distributed Object Computing Conference, 2008. pp. 95-104.
- [3] V. Kasi e X. Tang, Design attributes and performance outcomes: A framework for comparing business processes, Southern Association for Information Systems., pp. 226-232, 2008.
- [4] A. Schneiders e F. Puhlmann, Variability mechanisms in e-business processes, in International Conference on Business Information Systems., 2006.
- [5] BRG. (2000). Defining business rules what are they really?. [Online]. Available: http://www.businessrulesgroup.org/first_paper/br0101.htm
- [6] OMG. (2014). Business Process Modelling Notation v1.0.1. [Online]. Available: http://www.omg.org/spec/BPMN/1.0.1/pdf
- [7] OASIS. (2014). OASIS Web Services Business Process Execution Language (WSPEL) TC. [Online]. Available: https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=wsbpel.
- [8] M. Milanicovic, D. Gasevic e R. Rocha, Modeling Flexible Business Processes with Business Rule Patterns, in IEEE International Enterprise Distributed Object Computing Conference., pp. 63-74, 2011.
- [9] J. Becker, K. Backhaus, M. Kugeler e M. Rosemann, Documentation of Flexible Business Processes - A Heuristic Case Study, in AMCIS 2009 Proceedings., 2009.
- [10] M. P. Papazoglou, Cloud blueprints for integrating and managing distributed software in Software Service and Application Engineering., pp. 10-19, 2010.
- [11] M. P. Papazoglou, P. Traverso, S. Dustdar e F. Leymann, Service-Oriented Computing: State of the Art and Research Challenges, in Computer., pp. 38-45, 2007.
- [12] R. S. Pressman, Engenharia de Software - Uma Abordagem Profissional., 6 ed., Editora McGraw Hill., 2011.
- [13] M. P. Papazoglou, P. Traverso, S. Dustdar e F. Leymann, Service-oriented computing: A research roadmap., in International Journal of Cooperative Information Systems., pp. 223-255, 2008.
- [14] V. Coscione, J. Cabot, P. Albert, P. Banaoui e J. Pernemont, A model driven approach for the development of flexible business rules out of a Java application, in Rules on the Web: Research and Applications., pp. 17-31, 2012.
- [15] I. Sommerville, Engenharia de Software., 9th ed., Ed. Rio de Janeiro: LTC., 2011.
- [16] G. REGEV, P. SOFFER e R. SCHMIDT, Taxonomy of Flexibility in Business Process Modeling, Development and Support., pp. 90-93, 2006.
- [17] M. Weise, Business Process Management: Concepts, Languages, Architectures., 1 ed., Berlin: Springer., 2009.
- [18] M. H. SCHONENBERG, B. S. MANS, N. C. RUSSEL, N. A. MULYAR e W. M. P. van der AALST, Towards of Process Flexibility., in International Conference on Advanced Information Systems Engineering., pp. 81-84, 2008.

## System to locate job opportunities for graduating students

Suhair Amer and Fei Shen
Department of Computer Science,
Southeast Missouri State University, One University plaza, Cape Girardeau, MO, USA 63701
samer@semo.edu

**Abstract -** this paper explains the analysis, design, implementation and evaluation of web-based prototype that lists computer science and computer information system job opportunities to graduating students from these degrees. It is not a search engine but a non-traditional website that lists links to all search engines that perform specifically this task. The average time to complete this task is 11.20min. The mode is 11min, and the middle is also 11min. The standard deviation is 2.68. The average score they give for interface appeal is 8.0/10.00.

**Keywords -** interaction design, finding a job

## 1. Introduction

It used to be that when designing a system, a lot of time and code is devoted to the user interface. This had changed with modern window managers, interface builders and toolkits. It used to be that the user interface portion of code was between 29% and 88% [Sutton and Sprague 1978]. Artificial intelligence applications it was about 40% to 50% of code [Fox 1986][ Mittal et al. 1986]. It is believed that user interface software is more difficult than creating other kind of software because it requires iterative design, need to apply software engineering techniques and sometimes multiprocessing is required to deal with asynchronous events [Myers 1992]. Interaction among users and devices have evolved from one-to-one to many-to-many interaction relationship [Grguric et al. 2016]. Many tools have been created to ease interface programming [Harrison and Hi 1989] [Myers 1992]. For example, MacApp tool from Apple can reduce development time by a factor of five [Schnucker 1986]. User-centered design and having effective user engagement is an important component to a successful system [Smith and Dunckley 2016]. This paper explains the analysis, design, implementation and evaluation of a non-traditional web-based prototype that locates, specifically, computer science (CS) and computer information systems (CIS) job opportunities for graduating students. The techniques used to analyze, design and evaluate the system were adopted from [Rogers et al. 2011].

## 2. Analysis and design

First we identified design goals by asking questions similar to the following:

- Does the interface allow people to search CS/CIS related job opportunities?
- How long does it take for users to search CS/CIS related job opportunities, and can people maintain high productivity by using this interface?
- What happens when an error occurs?
- Does this interface provide all functions needed to search for CS/CIS related job opportunities?
- How long will take the user to learn how to use the interface?
- What kind of support is provided?
- Will user enjoy their experience using the interface?
- Do they feel this interface helpful?

Next, based on a couple of scenarios 2, use cases were developed. In use Case 1:

- Systems displays the options for input job keywords
- Systems displays the options for frequent job search keyword tags for selection
- Users input the job search keywords in the search box
- Users click the "Search Button" for search
- System displays all the results list about related job opportunities
- Users click the bookmark symbol to bookmark the intended job opportunities.
