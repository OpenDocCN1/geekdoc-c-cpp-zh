# Model Driven Architecture for Development Test Automation Tools

Wilson Hissamu Shirodo
Department of Computer
Londrina State University
Londrina-PR, Brazil
hissamu.shirado@gmail.com

Jandira Guenka Palma
Department of Computer
Londrina State University
Londrina-PR, Brazil
jgpalma@uel.br

Vanessa Matias Leite
Department of Computer
Londrina State University
Londrina-PR, Brazil
vanessa.matiasleite@gmail.com

Abstract— Embedded systems are present in various branches of the human activity, to the point of up to 98% of the produced processors in world have been allocated in applications of this type in 2002. Given this wide applicability of embedded systems, it is common to find them in critical systems or equipment, making the testing phase during the development process of crucial importance. This proposal seeks for new development paradigms, called Model Driven Development, also known as MDD and MDA (Model Driven Architecture). Against this background, this work intends to present a proposal of test automation system's development for embedded systems that can be oriented by these architectures and reconcile these two research fronts.

Among the factors that contributes for this situation are the fact that the development of an effective program of test automation involves itself a development cycle, which in many cases involves a high cost of implementation and maintenance of these automation systems [7] [8].

Keywords: Embedded Systems; Software Testing; Testing Automation; MDA.

# I. INTRODUCTION

The manufacturing industry requires a high dynamics of releases of new products with differentiated features and functionalities depending on the market demand [1]. One way usually adopted to meet these requirements is achieved through application of electronics and embedded computing in various products and branches of human activity [2] [3].

However, despite these facts, problems in these components may result in high costs arising from recalls, damage to corporate image or in extreme cases, it may cause irreparable losses to its users. Thus, testing is an important step in the process of development of software embedded in these processes. However testing activities are characterized by being a very slow, costly and repetitive phase in the development process. Polo [4] states that testing activities can represent up to 60% of all the efforts and costs of a software development project.

Faced with this scenario, according to Polo [4], Fewster and Graham [5] and [6] Binder, applying automated test methods can contribute significantly to save time and other resources when compared to manual testing processes, since it allows quickly identification of faults, agility in the debugging process, capture and analysis of results consistently in addition to facilitate the execution of regression tests throughout the development process. Nevertheless, despite all of the advantages pointed out by the authors, currently this practice is not widespread within software development companies [7].

In another perspective, researches and other initiatives directed to improve processes and methodologies focused on the development of software have been emerged, such as the proposals MDD-Model Driven Development and MDA-Model Driven Architecture, the latter being an implementation of the MDD presented and maintained by the OMG – Object Management Group.

This work is organized as follows: section 2 discusses the MDA concepts, software testing and other theoretical concepts that will provide the theoretical basis on the subject. Section 3 presents the proposal of this study, which is developing a process that aim to model and code functional test automation systems based on MDA. Section 4 presents the analysis results that are obtained from an experimental test and bibliography. Finally in section 5 the conclusions of this work are presented.

# II. THEORETICAL FOUNDATIONS

Test activities are present in the development processes of any product, not being different for software products. However, during the process of software development, testing activities are generally expensive in terms of time and cost, representing between 30% to 60% of all costs of a project depending on the criticality and complexity [7] [4].

Automation of part of tests in a project is cited by several authors [7] as a solution to the reduction of these adverse impacts, so that various technologies and tools for automation of tests have been proposed and developed over time, as the technologies of capture and replay, XUnit frameworks and automation tools for testing data combination [4]. However, it is relevant to note that the test automation is a task that goes far beyond simple application or use of a technology or tool. The development of an efficient automation system involves an own development cycle covering crucial phases, from planning, modeling, coding and implementation of automated tests [8] [9].

In front to this scenario, it is introduced the concepts of Model-Driven Development-MDD. The MDD is a