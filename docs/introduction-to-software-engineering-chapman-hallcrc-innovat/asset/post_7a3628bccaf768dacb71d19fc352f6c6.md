
However, this is not the case. A good requirements review indicates if the requirements are close to being satisfactory, if they are correct but incomplete, or if they are incorrect. (In actuality, all three of these things frequently occur simultaneously in the same software project. However, it is conceptually simpler for our discussion to consider requirements where only one of these things happens at a time.) Even if the software's requirements are expected to undergo one or more additional iterations, the process is certain to be much more efficient if any incorrect requirements are detected early, before too much effort goes into developing software based on these erroneous requirements.

Notice what this view of requirements suggests about software testing. In an academic setting, a student can argue with an instructor that his or her program is correct because it met the requirements as set by the instructor. Often such conversations are exacerbated by an ambiguity in the project specifications as set by the instructor. Only those test cases that are consistent with the instructor's specifications are considered to be fair.

Unfortunately, obtaining good requirements is more essential than this purely academic view of software development would indicate. If the requirements are not satisfactory because of being incomplete or not being what the customer really wanted, then the eventual agreement of the software with the (incorrect) initial requirements does not mean that the software will be correct or that it will be a success in the marketplace. Think of building a thirty-story building on top of a set of thin wooden boards that rest directly on top of a sandy beach. The rest of the building may match the wooden boards precisely, but the entire structure is inherently unstable.

Clearly, requirements reviews are important, even if they are expected to be repeated as part of an iterative software development process. Even in a relatively noniterative process such as the classical waterfall process, there may be multiple requirements reviews. The first and last of such reviews are often called preliminary and critical requirements reviews, respectively.

There is another way for you to understand the importance of a professionally run requirements review. Let us begin by estimating the cost of holding the requirements review meeting itself. The typical work year consists of 52 weeks of 40 hours each, or approximately 2,000 hours. The typical "loaded cost" of a software engineer includes the following costs:

- His or her yearly salary
- Fringe benefits (approximately 25 to 30 percent)
- The average prorated cost of technical writing, secretarial, custodial, and human resources (personnel) support staff
- The average prorated cost of computer maintenance, network manager, and other technical support staff
- The prorated cost of equipment, utilities, and other physical costs

This is frequently considered to be well in excess of $100,000 per year, or roughly $50 per hour, even for very junior personnel. Therefore, a four-hour meeting with five people presents costs of at least a thousand dollars, and probably a whole lot more, assuming that there was no preparation time needed for the meeting, no coordination of schedules was necessary to schedule the meeting, and that no time was needed to travel to the meeting.

A more realistic estimate for a system of the same size is eight hours of meetings, ten people attending the meeting, with two days of preparation for the meeting. Typically, at least three people are part of the requirements presentation and, thus, they are involved with the preparation time including rehearsals, preparation of the documents, slides, transparencies, or computer-generated multimedia presentation; and proofreading the documents to be handed out at the meeting. Another fifteen minutes should be allowed for travel each way, even if the meetings are scheduled in the conference room down the hall. Because of limits to the attention span of human beings, such meetings are often spread out over several days, due to the number of breaks that are usually necessary. This conservative estimate of cost is more than $6,500.

The expense is much larger in many environments. Note that there is no special expense listed separately for food, entertainment of customers, or travel to a customer's site. Clearly, reviews must be taken seriously. Wasting the customer's time or that of your upper-level management is not recommended.

Now that we have established the importance of requirements reviews, it is time to describe how they should be conducted. We will describe two types of requirements reviews: (1) a typically relatively formal review process performed in a meeting and (2) an inspection of the requirements, usually done by one or more individuals but without formal presentations. Use the discussion here as a guide to how a requirements review should be conducted within the artificial confines of a software engineering class. In an actual software requirements review in industry or government, there may be company policies that supersede the suggestions here. If so, use the company policy.

We first consider a requirements review that is performed during a formal meeting. The most effective reviews have a person responsible for taking notes and providing a transcript of the meeting. The purpose of the note taker is to provide a written document that indicates any changes made to the requirements as part of the meeting. Such written documentation is provided to all meeting participants after the meeting is over. This allows the organization to have a complete record of all major actions on the project. Reviews are often recorded using audio recorders, with some organizations also using video or electronic storage of data passed by means of conferencing systems.

Generally, one person is responsible for the organization of the presentation. The person may be called the requirements team manager. In some organizations, he or she may also be the project manager. In other organizations, he or she may have no other project administrative responsibility. In any case, the person will introduce the members of the requirements presentation team and coordinate the rest of the discussion.

A checklist for a requirements review meeting is given in Table 3.11.

| TABLE 3.11 Checklist for a Requirements Review Meeting |
| :--- |
| Presentation rehearsed. |
| Time of presentation within allotted limits. |
| Sufficient time is available for questions. |
| People who can answer technical questions are in attendance. |
| Slides, transparencies, and multimedia materials checked for accuracy. |
| Slides and multimedia materials checked for spelling. |
| Paper or digital copies of slides and multimedia materials are available to all participants. |
| Meeting room has all necessary equipment: microphones, overhead projector, slide projector, videodisk/videotape player and monitor, tablet/projector hookup, computer-monitor hookup, etc. Networks and connectivity needed to control presentation from devices such as smartphones, including Bluetooth, infrared, and ad hoc networks, are available. |
| An attendance list with names, addresses, phone numbers, and affiliations is passed around, and all attendees sign it. |

The details given at the requirements review will depend on the nature of the review. At a preliminary requirements review, the requirements may be given at a very high level. This is especially true for software development that follows the classical waterfall model. Most other requirements reviews are much more detailed.

The organization of a requirements review presentation is generally guided by the organization of the software. A typical review presentation has the following topics:

- Introduction
- System Overview
- Subsystem Requirements
- Subsystem 1 Requirements
- Subsystem 2 Requirements
- Subsystem 3 Requirements
- Subsystem 4 Requirements
- Subsystem 1 Interfaces
- Subsystem 2 Interfaces
- Subsystem 3 Interfaces
- Subsystem 4 Interfaces
- Proposed Resources
- Proposed Schedule
- Potential Problems
- Summary
