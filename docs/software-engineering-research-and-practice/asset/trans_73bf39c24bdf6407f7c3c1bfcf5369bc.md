

## 4. 场景和用例

Based on several scenarios some use cases were created. Next is an example of a use case:

- 1. The system displays a welcome message to the user, also identifying the system itself.
- 2. The system provides the user with a search prompt.
- 3. The user chooses the general subject they need help and clicks the submit button.
- 4. If the system finds at least one tutor that matches the criteria:
    - a. The system presents the user with the list of tutors.
    - b. User selects a tutor, go to 7.
- 5. If the system cannot find at least one tutor:
    - a. Display error message to the user.
    - b. Display list of "trusted" tutors.
- 6. If no criteria (or the "I don't know" option) was selected:
    - a. Display error message to the user.
    - b. Display list of "trusted" tutors.
- 7. Display tutor's profile.

The requirements are also presented in a Voleo Shell format (tables 2 to 12).

| Requirement # 1 | Use Case 1, step 1 |
|---|---|
| Description: | Display a welcome message, identify system. |
| Rationale: | Welcome the user, make sure they know that they are accessing the system they are looking for. |
| User Satisfaction: | 3 |
| User Dissatisfaction: | 2 |
| Priority: | Low |
| Dependencies: | |

| Requirement # 2 | Use Case 1, step 2 |
|---|---|
| Description: | Provide the user with a working search feature. |
| Rationale: | Allows the user to search for tutors based on the class they have or the subjects that they selected. |
| User Satisfaction: | 5 |
| User Dissatisfaction: | 5 |
| Priority: | Highest |
| Dependencies: | |

| Requirement # 3 | Use Case 1, step 4a |
|---|---|
| Description: | System searches for and displays to user a list of applicable tutors. |
| Rationale: | The user generated criteria gathered needs to be used to find an applicable tutor. |
| User Satisfaction: | 5 |
| User Dissatisfaction: | 5 |
| Priority: | Highest |
| Dependencies: | Requirement 2 |

| Requirement # 4 | Use Case 1, step 5 |
|---|---|
| Description: | Display a list of "trusted" tutors if the system cannot find an applicable tutor with the given criteria. |
| Rationale: | Poor criteria may result from a stressed or unsure user; this shouldn't derail their search for a tutor. |
| User Satisfaction: | 4 |
| User Dissatisfaction: | 4 |
| Priority: | Mid |
| Dependencies: | Requirement 3 |

| Requirement # 5 | Use Case 1, step 6 |
|---|---|
| Description: | A catch-all "I don't know" option, skips to "trusted" tutor list. |
| Rationale: | If the stressed user can't provide good criteria, this also shouldn't prevent them from finding someone who can help. |
| User Satisfaction: | 4 |
| User Dissatisfaction: | 4 |
| Priority: | Mid |
| Dependencies: | Requirement 3 |

| Requirement # 6 | Use Case 1, step 7 |
|---|---|
| Description: | Display the selected tutor's contact profile. |
| Rationale: | Show the user the contact information they are searching for. |
| User Satisfaction: | 5 |
| User Dissatisfaction: | 5 |
| Priority: | Highest |
| Dependencies: | Requirement 3 |

| Requirement # 7 | Use Case 1, step 2, backend function |
|---|---|
| Description: | Allow instructors/administration to add tutors to the system. |
| Rationale: | Tutors added solely through the source code make it difficult to add tutors; it would require changing the source code and recompiling anytime a new tutor was needed. |
| User Satisfaction: | 3 |
| User Dissatisfaction: | |
| Priority: | Mid to high |
| Dependencies: | |

| | |
|---|---|
| User Satisfaction: | 4 |
| User Dissatisfaction: | 2 |
| Priority: | Low |
| Dependencies: | Requirement 7 |

| Requirement # 11 | Use Case 1, step 4a, backend function |
|---|---|
| Description: | Sort tutors in a "queue" style. |
| Rationale: | Reorder the tutors as users view their profile; prevent a single tutor being at the top of the page, hopefully balancing the load of users across all tutors. |
| User Satisfaction: | 3 |
| User Dissatisfaction: | 5 |
| Priority: | Low |
| Dependencies: | Requirement 3 |

| Requirement # 8 | Use Case 1, step 7, backend function |
|---|---|
| Description: | Do not display a tutor if it is after a certain date. |
| Rationale: | Tutors are students too; they graduate and leave. The former tutor shouldn't be contacted by new users after a date that is specified when the tutor is added to the system. The function could also be configured to remove the tutor entirely. |
| User Satisfaction: | 3 |
| User Dissatisfaction: | 3 |
| Priority: | Low |
| Dependencies: | Requirement 3 |

Regarding the conceptual model, the system's main design aspect is to keep it simple, and provide the user with limited options to work with. Since the system's task is to provide a student user with contact information of a tutor, it should be kept fairly simple to accomplish. The method for finding a tutor would be similar to an Advanced Google search: selecting specific criteria to narrow down the results of a query.

| Requirement # 9 | Use Case 1, step 7, backend function |
|---|---|
| Description: | Only display a tutor's phone number (if it was provided) during a certain time. |
| Rationale: | Prevents new users from finding a tutor's phone number and calling or text messaging them at an inappropriate time. Cannot affect users who already have the tutor's phone number (obviously). |
| User Satisfaction: | 3 |
| User Dissatisfaction: | 1 |
| Priority: | Low |
| Dependencies: | Requirement 3 |

Regarding the mental model, ideally, the user's mental model will be almost as simple as the conceptual model. Requiring an unnecessarily complex mental model would put undue stress on a student that is potentially stressed. The user should only need to know how to navigate to the system is and what class they want help in. After arriving to the page, the user should select their criteria to the best of their abilities and choose a tutor from the resulting list. They then can choose how to contact the tutor based on the information that is presented to them.

Upon analysis of the above information, the conceptual model should be tweaked to allow the user a fail-safe way of finding a tutor. A user needing to find a tutor is probably going to be stressed out, not being able to find one in the system would add to that stress.

| Requirement # 10 | Use Case 1, step 1, additional features |
|---|---|
| Description: | Show recently viewed tutors on homepage. |
| Rationale: | Keep users from needing to research for a tutor they have viewed before. |

In addition to the primary method explained in the original conceptual model, a secondary method for finding a tutor would be a list of "trusted" tutors, to act as a "hub" of sorts. This list would be comprised of tutors who are more experienced, thus more likely to be able to help the student or know the criteria needed to find someone that can help. An “I don’t know” option, would take advantage of this “hub.” This “hub” could also be used as a last resort, should the system not be able to find a tutor with the specified criteria.

Then we identified potential interface design problems such as the following:

- The system may not be able to scale well:
    - Number of courses supported:
        - More courses mean more options a user would need to search through.
    - Difficulty (100, 200 levels, etc.):
        - The higher difficulty of the courses will mean that we are less likely to have knowledgeable tutors available.
        - Knowledgeable tutors may not be available as the tutors may graduate, transfer, etc.
- Tutor's contact information:
    - A tutor may not be willing to share any contact information other than their University provided email address, due to privacy concerns.
    - A tutor may not have any other methods of contacting them, aside from their email address.
    - A tutor may not check their email or other contact methods for new messages.
        - A method of contact built into the system would have the same problem.

Two initial designs were investigated. The first design is a combination of search and results. It does not require a search or an “I don’t know” button because the list is to update automatically as the user changes the information in the list boxes. It would be implemented using AJAX in VB (or C#) ASP.NET. The second design is very similar to the first, but splits the search and results sections into 2 pages. This lessens the chance of information overload on the user and makes it simpler to implement. It could be implemented in VB or (C#) ASP.NET or a WCF Windows form VB (or C#) application. Both use a server to host the tutor data. Both designs share the same tutor profile. It lists the name, a picture (if available), contact information, a quote (if available), their CS, CIS, and other technology courses taken and skills that they are known to have. The administration portal page is not shown. Both designs will work, however, the first design does have the risk of the user becoming lost in the mass of information. This is, obviously, a bad situation to put a stressed student in. The second design solves that problem by splitting them up into more than one page, at the cost of slightly more complexity. Due to the development time constraints of this project, the second design using ASP.NET would be faster to implement into a working system chosen.

## 3. 实现

The system was developed using Visual Basic. Figure 1 to 7 show different forms that are used by the system and output produced when testing the system.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_171_0.png)

Figure 1: Main form

![](img/c6b1bfa9df48bd78e0ae00d345623c12_171_1.png)

Figure 2: More information form

