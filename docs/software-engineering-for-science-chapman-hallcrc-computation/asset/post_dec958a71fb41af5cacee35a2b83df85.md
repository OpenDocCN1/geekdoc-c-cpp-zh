
- The need to identify the most appropriate parallelization strategy for scientific software algorithms
- The presence of complex communication or I/O patterns that could degrade performance
- The need for fault tolerance and task migration mechanisms to mitigate the need to restart time-consuming, parallel computations due to software or hardware errors

- Coding
  - Highly specialized skill set required in numerical algorithms and systems (to squeeze out performance)

- Validation and Verification
  - Results are often unknown when exploring novel science or engineering areas and algorithms
  - Popular software engineering tools often do not work on the architectures used in computational science and engineering

- Deployment
  - Larger node and core sizes coupled with long runtimes result in increased likelihood of failure of computing elements
  - Long software lifespans necessitate porting across multiple platforms

In addition to the challenges presented by these methodological differences, scientific software development also faces people-related challenges. First, educational institutions teach students high-level languages and programming techniques. As a result, there is a lack of developers with knowledge of relevant languages, like Fortran, or low-level skills to handle tasks like code optimization. Second, the dearth of interdisciplinary computational science programs is reducing the pipeline of graduates who have the experience required to be effective in the scientific software domain. Furthermore, the lack of these programs is reducing the motivation for graduates to pursue careers in scientific software. Third, the knowledge, skills, and incentives present in scientific software development differ from those present in traditional software domains. For example, scientific developers may lack formal software engineering training, trained software engineers may lack the required depth of understanding of the science domain, and the incentives in the science domain focus on timely scientific results rather than more traditional software quality/productivity goals.

The continuing increase in the importance and prevalence of software developed in support of science motivates the need to better understand how software engineering is and should be practiced. Specifically, there is a need to understand which software engineering practices are effective for scientific software and which are not. Some of the ineffective practices may need further refinements to fit within the scientific context. To increase our collective understanding of software engineering for science, this book consists of a collection of peer-reviewed chapters that describe experiences with applying software engineering practices to the development of scientific software.

Publications regarding this topic have seen growth in recent years as evidenced by the ongoing Software Engineering for Science workshop series [1–5], workshops on software development as part of the IEEE International Conference on eScience 2–3 conference, and case studies submitted to the Working towards Sustainable Scientific Software: Practice and Experiences workshop series 4–5. Books such as Practical Computing for Biologists [6] and Effective Computation in Physics [8] have introduced the application of software engineering techniques to scientific domains. In 2014, Nature launched a new section, Nature Toolbox 5, which includes substantial coverage of software engineering issues in research. In addition, this topic has been a longstanding one in Computing in Science and Engineering (CiSE) 7, which sits at the intersection of computer science and complex scientific domains, notably physics, chemistry, biology, and engineering. CiSE also has recently introduced a Software Engineering Track to more explicitly focus on these types of issues 8. EduPar is an education effort aimed at developing the specialized skill set (in concurrent, parallel, and distributed computing) needed for scientific software development [79].

## Overview of Book Contents

We prepared this book by selecting the set of chapter proposals submitted in response to an open solicitation that fit with an overall vision for the book.

- 1http://www.SE4Science.org/workshops
- 2http://science2010.org/pdf/cse%20workshop.pdf
- 3http://software.ac.uk/maintainable-software-practice-workshop
- 4http://opensourcescience.meta.jnl.com/collections/special/working-towards-sustainable-software-for-science/
- 5http://opensourcescience.meta.jnl.com/collections/special/working-towards-sustainable-software-for-science-and-experiences/
- 6http://practicalcomputingforbiologists/textbook/
- 7http://computingnow.org/cis/
- 8https://www.computer.org/cms/Computer.org/ComputingNow/docs/2016-software-engineering-track.pdf
- 9http://grid.cs.gsu.edu/ tccp/curriculum/?q=edupar
- 10http://ideas-productivity.org

The chapters underwent peer review from the editors and authors of other chapters to ensure quality and consistency.

The chapters in this book are designed to be self-contained. That is, readers can begin reading whichever chapter(s) are interesting without reading the prior chapters. In some cases, chapters have pointers to more detailed information located elsewhere in the book. That said, Chapter 1 would provide a detailed overview of the Scientific Software lifecycle. To group relevant material, we organized the book into three sections. Please note that the ideas expressed in the chapters do not necessarily reflect our own ideas. As this book focuses on documenting the current state of software engineering in scientific software development, we provide an unvarnished treatment of lessons learned from a diverse set of projects.

## General Software Engineering

This section provides a general overview of the scientific software development process. The authors of chapters in this section highlight key issues commonly arising during scientific software development. The chapters then describe solutions to those problems. This section includes three chapters.

Chapter 1, Software Process for Multiphysics Multicomponent Codes provides an overview of the scientific software lifecycle, including a number of common challenges faced by scientific software developers (note readers not interested in the full chapter may find this section interesting). The chapter describes how two projects, the long-running FLASH and newer Amanzi, faced a specific set of these challenges: software architecture and modularization, design of a testing regime, unique documentation needs and challenges, and the tension between intellectual property and open science. The lessons learned from these projects should be of interest to scientific software developers.

Chapter 2, A Rational Document Driven Design Process for Scientific Software argues for the feasibility and benefit of using a set of documentation drawn from the waterfall development model to guide the development of scientific software. The chapter first addresses the common arguments that scientific software cannot use such a structured process. Then the chapter explains which artifacts developers can find useful when developing scientific software. Finally, the chapter illustrates the document driven approach with a small example.

Chapter 3, Making Scientific Software Easier to Understand, Test, and Communicate through Software Engineering argues that the complexity of scientific software leads to difficulties in understanding, testing, and communication. To illustrate this point, the chapter describes three case studies from the domain of computational plant biology. The complexity of the underlying scientific processes and the uncertainty of the expected outputs makes adequately testing, understanding, and communicating the software a challenge. Scientists who lack formal software engineering training may find these
