# The process of developing a system to find tutors

Suhair Amer and Kolton Benoit
Department of Computer Science,
Southeast Missouri State University, One University plaza, Cape Girardeau, MO, USA 63701 sameer@semo.edu

Abstract- This paper describes the process of developing a system to find tutors. This was a project required in a Human Computer Interaction undergraduate course where analysis, design, implementation and evaluation are required.

Keywords: HCI, analysis, design, tutor

# 1. Introduction

The amount of information stored and to be retrieved is massive. Information can be retrieved from the internet using specialized tools known as search engine. This is viewed as a simple software program that searches for the needed information based on keywords supplied by a user. A search can be performed using syntactic or semantic analysis. A large number of Semantic Web search engines have emerged recently which are based on different design principles and provides different levels of support for users and/or applications. There are more advanced techniques used for retrieving information. More information regarding semantic search can be found at [Liu and Zhang 2010] [Miller 2008][Spivack 2009] [Madhu 2011] [Sudeepthi 2012] [Ding et al. 2004] [Radhakrishnan 2007] [Bhagdev et al. 2008] [Chiang et al. 2001] [Bhagwat and Polyzotis 2005] and[Zou 2008]. This paper describes the experience of an undergraduate student who attempted to develop a simple system utilizing human computer interaction concepts.

Then usability and user experience questions were formulated. Examples of such questions are:
* Can the system store/keep the information on the tutors?
* Can it search for appropriate tutors depending on what the user needs?
* What if it can’t find a suitable tutor?
* What if the use doesn’t know what they need help for?
* How easy is it to navigate the interface? Can the user be lost in it too easily?
* How does the system allow the user to contact the tutor(s) it found?

Then user's needs, requirements and main tasks are formalized. The user needs to be able to search for a tutor to help them with their class. Upon finding a potential tutor, the user needs to be presented with multiple methods of contacting them. These methods could be more formal, such as through email or telephone, or less formal, such as various social media outlets. The system should also provide a picture of the tutor to facilitate the old-fashioned communication method: face-to-face. If the system cannot find a suitable tutor, due to a lack of such a tutor or poor search criteria, the system should direct user to a group of default or “trusted” tutors; people who may be able to help, or point them to someone who can help, regardless of what criteria are provided. An “I don’t know” option would provide the user with the trusted tutors list. Table 1 relates user intention to the system’s responsibility.

Table 1: relating user intention to the system’s responsibility

| User Intention | System Responsibility |
|---|---|
| Access system. | Welcome the user. |
| Search for tutors. | Obtain criteria from user. |
| Find suitable tutors. | Find tutors based on criteria and present them to the user. |
| Select a single tutor from suitable tutors. | Display tutor profile, including contact info. |

# 2. Analysis and Design

The first step was to identify usability and user experience goals such as keeping track of tutors for CS and CIS courses, encouraging contact between tutor and the user (the student), being able to easily find tutors in subject user is searching for, being able to easily navigate the interface, and providing an “I don’t know” option to help users find a tutor. The system should be helpful, motivate the user to contact a tutor, and be useable under high stress.