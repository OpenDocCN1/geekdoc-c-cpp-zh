

- Scientists are often unfamiliar with advanced software engineering techniques and do not have enough time to learn them, therefore we should describe software engineering techniques with concepts more familiar to scientists.

- Iterative hypothesis testing and search-based pseudo-oracles can be used to help scientists produce rigorous test suites in the face of a dearth of a priori information about its behavior.

## Chapter 4

- The complexity of multiphysics scientific models and the presence of heterogeneous high-performance computers with complex memory hierarchies requires the development of complex software, which is increasingly difficult to test and maintain.

- Performing extensive software testing not only leads to software that delivers more correct results but also facilitates further development, refactoring, and portability.

- Developers can obtain quality tests by using granular tests at different levels of the software, e.g., fine-grained tests are foundational because they can be executed quickly and localize problems while higher-level tests ensure proper interaction of larger pieces of software.

- Use of an automated testing framework is critical for performing regular, possibly daily, testing to quickly uncover faults.

- Clearly defined testing roles and procedures are essential to sustain the viability of the software.

## Chapter 5

- Use of regular, automated testing against historical results, e.g., regression testing, helps developers ensure reproducibility and helps prevent the introduction of faults during maintenance.

- Use of regression testing can help developers mitigate against the oracle problem (lack of information about the expected output) and the tolerance problem (level of uncertainty in the output).

## Chapter 6

- The use of a scientific function testing platform with a compiler-based code analyzer and an automatic prototype platform can help developers test large-scale scientific software when unit tests are sparse.

- The function testing platform can help model developers and users better understand complex scientific code, modularize complex code, and generate comprehensive functional testing for complex code.

## Chapter 7

- The oracle problem poses a major challenge for conducting systematic automated testing of scientific software.
- Metamorphic testing can be used for automated testing of scientific software by checking whether the software behaves according to a set of metamorphic relations, which are relationships between multiple input and output pairs.
- When used in automated unit testing, a metamorphic testing approach is highly effective in detecting faults.

## Chapter 8

- Scientists can use domain-specific languages (DSLs) to implement well-engineered software without extensive software engineering training.
- Integration of multiple DSLs from different domains can help scientists from different disciplines collaborate to implement complex and coupled simulation software.
- DSLs for scientists must have the following characteristics: appropriate level of abstraction for the meta-model, syntax that allows scientists to quickly experiment, have tool support, and provide working code examples as documentation.

## Chapter 9

- Multi-language software, specifically Fortran, C, and C++, is still important and requires care on the part of library developers, benefiting from concrete guidance on how to call Fortran from C/C++ and how to call C/C++ from Fortran.
- Mapping of all common C-based constructs in multiple versions of Fortran allows developers to use different versions of Fortran in multi-language software.

## Chapter 10

- Use of modern software engineering practices helps increase the sustainability, quality and usefulness of large scientific projects, thereby enhancing the career of the responsible scientists.
- Use of modern software engineering practices enables software developers and research scientists to work together to make new and valuable contributions to the code base, especially from a broader community perspective.
- Use of modern software engineering practices on large projects increases the overall code capability and quality of science results by propagating these practices to a broader community, including students and post-doctoral researchers.

![](img/4b15c73ed864041fd1601b6ff3807ae0_35_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Chapter 1

## Software Process for Multiphysics Multicomponent Codes

Anshu Dubey, Katie Antypas, Ethan Coon, and Katherine Riley

| Section | Page |
|---------|------|
| 1.1 Introduction | 2 |
| 1.2 Lifecycle | 3 |
| 1.2.1 Development Cycle | 4 |
| 1.2.2 Verification and Validation | 4 |
| 1.2.3 Maintenance and Extensions | 6 |
| 1.2.4 Performance Portability | 7 |
| 1.2.5 Using Scientific Software | 7 |
| Key Insights | 7 |
| 1.3 Domain Challenges | 8 |
| Key Insights | 9 |
| 1.4 Institutional and Cultural Challenges | 9 |
| Key Insights | 11 |
| 1.5 Case Studies | 12 |
| 1.5.1 FLASH | 12 |
| 1.5.1.1 Code Design | 12 |
| 1.5.1.2 Verification and Validation | 13 |
| 1.5.1.3 Software Process | 16 |
| 1.5.1.4 Policies | 17 |
| 1.5.2 Amanzi/ATS | 19 |
| 1.5.2.1 Multiphysics Management through Arcos | 20 |
| 1.5.2.2 Code Reuse and Extensibility | 20 |
| 1.5.2.3 Testing | 21 |
| 1.5.2.4 Performance Portability | 22 |
| Key Insights | 23 |
| 1.6 Generalization | 23 |
| Key Insights | 24 |
| 1.7 Additional Future Considerations | 25 |
| Acknowledgments | 26 |

### 1.1 Introduction

Computational science and engineering communities develop complex applications to solve scientific and engineering challenges, but these communities have mixed record of using software engineering best practices [43, 296]. Many codes developed by scientific communities adopt standard software practices when the size and complexity of an application become too unwieldy to continue without them [30]. The driving force behind adoption is usually the realization that without using software engineering practices, the development, verification, and maintenance of applications can become intractable. As more codes cross the threshold into increasing complexity, software engineering processes are being adopted from practices derived outside the scientific and engineering domain. Yet the state of the art for software engineering practices in scientific codes often lags behind that in the commercial software space [16, 36, 52]. There are many reasons: lack of incentives, support, and funding; a reward system favoring scientific results over software development; limited understanding of how software engineering should be promoted to communities that have their own specific needs and sociology [22, 35].

Some software engineering practices have been better accepted than others among the developers of scientific codes. The ones that are used often include repositories for code version control, licensing process, regular testing, documentation, release and distribution policies, and contribution policies [21, 22, 30, 32]. Less accepted practices include code review, code deprecation, and adoption of specific practices from development methodologies such as Agile [9]. Software best practices that may be effective in commercial software development environments are not always suited for scientific environments, partly because sociology and partly because of technical challenges. Sociology manifests itself as suspicion of too rigid a process or not seeing the point of adopting a practice. The technical challenges arise from the nature of problems being addressed by these codes. For example, multiphysics and multicomponent codes that run on large high-performance computing (HPC) platforms put a large premium on performance. In our experience, good performance is most often achieved by sacrificing some of the modularity in software architecture (e.g. [28]). Similarly lateral interactions in physics get in the way of encapsulations (see Sections 1.3 and 1.4 for more examples and details).

This chapter elaborates on the challenges and how they were addressed in FLASH [26, 33] and Amanzi [41], two codes with very different development timeframe, and therefore different development paths. FLASH, whose development began in the late 1990s, is among the first generation of codes that adopted a software process. This was in the era when the advantages of software engineering were almost unknown in the scientific world. Amanzi is from the “enlightened” era (by scientific software standards) where a minimal set of software practices are adopted by most code projects intending

