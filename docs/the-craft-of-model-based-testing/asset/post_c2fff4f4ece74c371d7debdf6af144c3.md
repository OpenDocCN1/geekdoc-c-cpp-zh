
# THE PRACTICE OF MODEL-BASED TESTING

![](img/0096fa764a08ff27c5cf778d518ab893_252_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# Chapter 11 About the International Software Testing Qualification Board

According to its website (www.istqb.org) the International Software Testing Qualification Board (ISTQB®) “is the de facto standard in certification of software testing competencies.” The ISTQB offers three levels of software testing certification—Foundation, Advanced, and Expert. New modules are being added in four topic areas—agile, automotive, usability, and model-based testing (MBT). As of June 2015, the ISTQB had certified 410,803 testers in more than 100 countries worldwide.

## 11.1 The ISTQB Organization

The ISTQB is a nonprofit organization, it is composed of 50 member boards (these are generally country-specific) that serve 72 countries, and has accredited more than 250 training providers. The vision statement (text quoted from the ISTQB website is in italic font):

> “To continually improve and advance the software testing profession by:
> - Defining and maintaining a Body of Knowledge which allows testers to be certified based on best practices.
> - connecting the international software testing community,
> - and encouraging research.”

The mission statement, also quoted from the ISTQB website is

1. "We promote the value of software testing as a profession to individuals and organizations."
2. "We help software testers to be more efficient and effective in their work, through the certification of competencies."
3. "We enable testers to progress their career through a Professionals' Code of Ethics and a multi-level certification pathway that provides them with the skills and knowledge they need to fulfil their growing responsibilities and to achieve increased professionalism."
4. "We continually advance the Testing Body of Knowledge by drawing on the best available industry practices and the most innovative research, and we make this knowledge freely available to all."
5. "We set the criteria for accrediting training providers, to ensure consistent delivery of the Body of Knowledge, world-wide."
6. "We regulate the content and coverage of exam questions, the examination process, and the issuing of certifications by official examination bodies."
7. "We are committed to expanding software testing certifications around the world, by admitting member boards into the ISTQB®. These boards adhere to the constitution, bylaws, and processes defined by the ISTQB®, and participate in regular audits."
8. "We nurture an open international community, committed to sharing knowledge, ideas, and innovations in software testing."
9. "We foster relationships with academia, government, media, professional associations and other interested parties."
10. "We provide a reference point against which the effectiveness of testing services can be evaluated, by maintaining our prominence as a respected source of knowledge in software testing."

As an all-volunteer organization, with the exception of paid staff at the world headquarters in Belgium and in the country offices, the ISTQB is governed by an Executive Committee (president, vice president, treasurer, and secretary) elected by the General Assembly, which is composed of representatives from the member boards. The work is done by Working Groups that are chartered by the General Assembly. The MBT extension to the Foundation Level Syllabus is one such working group. Members of the working groups are generally well recognized both within their respective countries and also internationally.

## 11.2 Certification Levels

ISTQB certification is done at three levels: Foundation, Advanced, and Expert. At the Foundation Level there are existing extensions: Agile Tester and Model-Based Tester. In addition, there are planned extensions for Usability Tester and Automotive Tester. The Advanced Level certification is divided into three roles—Test Manager, Test Analyst, and Technical Test Analyst. As with the Foundation Level, there are two agile extensions—Organizational and Technical. On the Specialist side, there are planned extensions for Security Tester and Test Automation Engineer. The Expert Level has two certifications—Test Management and Improving the Test Process. Syllabi for all of these certifications are available for (free) download at the ISTQB website.

## 11.3 The ISTQB MBT Syllabus

The model-based testing extension to the Foundation Syllabus was approved by the ISTQB General Assembly in October 2015 [ISTQB 2015]. The Working Group was composed of an overall chair, and cochairs for the Author, Exam Question, Exam Question Reviewer, and an overall Review group. There were eight authors, twelve exam authors, four exam question reviewers, and thirteen members of the review group.

Each ISTQB syllabus has stated Learning Objectives, Expected Business Outcomes, and recommended times for training providers. The recommended training times fit into 12 hours of instruction, presumably spread over a two-day course. The ISTQB-stated Learning Objectives are quoted directly from the syllabus. Each Learning Objectives is linked to the section in this book where the material is covered.

### 11.3.1 Introduction to Model-Based Testing

This section describes the primary reasons that any organization should consider using MBT—effectiveness and efficiency. Both are consequences of the early modeling activity that improves communication among all the stakeholders in the development process. The automation of test execution supports more thorough testing (because the tests are derived from the models) and also realizes the long-sought goal of requirements tracing. The section cautions that MBT is not a cure-all for poor past testing performance. The effort must go into the models, and generated (and automatically executed) tests are only as good as the models from which they are derived. The introduction of MBT technology inevitably forces changes in the adopting organization’s development process; the first section concludes with experience-based advice. The stated Learning objectives are as follows:

#### 11.3.1.1 Objectives and Motivations for MBT

- Describe expected benefits of MBT
- Describe misleading expectations and pitfalls of MBT

#### 11.3.1.2 MBT Activities and Artifacts in the Fundamental Test Process

- Summarize the activities specific to MBT when deployed in a test process
- Recall the essential MBT artifacts (inputs and outputs)

#### 11.3.1.3 Integrating MBT into the Software Development Lifecycle

- Explain how MBT integrates into software development lifecycle processes
- Explain how MBT supports requirements engineering

### 11.3.2 Model-Based Testing Modeling

It is no great surprise that the section on modeling is the most comprehensive part of the syllabus. Most of this section of the syllabus speaks “about” modeling—there is very little actual modeling instruction. (In contrast, Part 1 of this book provides very comprehensive explanations of several different models, and advice on how best to use them.) Two example models are provided in Appendix A. One is of a UML Activity Diagram with generic symbols. It does not represent a particular application. The second example is presented as a state machine, but it violates the usual finite state machine formalisms by adding decision boxes. It is more like a blend of UML Activity Diagrams and traditional finite state machines. The section concludes with helpful advice about requirements tracing and the influence of MBT tools.

#### 11.3.2.1 Model-Based Testing Modeling

- Develop a simple MBT model for a test object and predefined test objectives using a workflow-based modeling language (refer to Section 8.1—“simple” means less than 15 modeling elements)
- Develop a simple MBT model for a test object and predefined test objectives using a state transition-based modeling language (refer to Section 8.2—“simple” means less than 15 modeling elements)
- Classify an MBT model with respect to the subject and to the focus
- Give examples of how an MBT model depends on the test objectives

#### 11.3.2.2 Languages for MBT Models

- Recall examples of modeling language categories commonly used for MBT
- Recall typical representatives of modeling language categories relevant for different systems and project objectives
