
33. **MILO.** [to Tock.] What's he looking for? [Tock shrugs.]
34. **Gatekeeper.** Ah! This is fine. [pulls out a medallion on a chain. Engraved in the medallion is “WHY NOT?”] Why not. That’s a good reason for almost anything .... a bit used perhaps, but still quite serviceable. There you are, sir. Now I can truly say: Welcome to Dictionopolis.

Finally, the exercises:

- 1. Develop the analog of a call graph (or collaboration diagram) for the characters in this excerpt.
- 2. What is the analog of pair-wise integration? How effective is this as a rehearsal technique? List several likely pairs of characters that would rehearse.
- 3. What is the analog of neighborhood integration? How effective is this as a rehearsal technique? Describe at least two neighborhoods of characters.
- 4. Can you find something that corresponds to an ASF?
- 5. A play director might schedule rehearsals in much the same way that a software development project would develop builds for integration testing. What builds do you find?
- 6. In what ways does the difference between ordinary and dress rehearsals correspond to the difference between integration and system testing?
- 7. What happens to this analogy if we take characters to be objects and cues to be messages? Take lines 1–7 as scene 1, lines 8–22 as scene 2, and lines 23–34 as scene 3, and then develop sequence diagrams for these three scenes.

## Reference

Regmi, D.R., Object-Oriented Software Construction Based on State Charts, Grand Valley State University Master’s project, Allendale, Michigan, 1999.

## Chapter 19

## GUI Testing

The main characteristic of any graphical user interface (GUI) application is that it is event driven. Users can cause any of several events in any order. Although it is possible to create GUI applications in which the event sequence is “guided,” many GUIs are deficient in this respect. GUI applications offer one small benefit to testers: there is little need for integration testing. Unit testing is typically at the “button level”; that is, buttons have functions, and these can be tested in the usual unit-level sense. The essence of system-level testing for GUI applications is to exercise the event-driven nature of the application. Unfortunately, most of the models in universal modeling language (UML) are of little help with event-driven systems. The main exception is behavioral models, specifically StateCharts and their simpler case, finite state machines.

### 19.1 The Currency Conversion Program

The currency conversion program is an event-driven program that emphasizes code associated with a GUI. A sample GUI built with Visual Basic is shown in Figure 19.1 (repeated from Chapter 2).

The application converts U.S. dollars to any of four currencies: Brazilian real, Canadian dollars, European Union euros, and Japanese yen. Currency selection is governed by the radio buttons (Visual Basic option buttons), which are mutually exclusive. When a country is selected, the system responds by completing the label; for example “Equivalent in ...” becomes “Equivalent in Canadian dollars” if the Canada button is clicked. Also, because GUIs sometimes have visually appealing aspects, the flag of the selected country is displayed. Either before or after currency selection, the user inputs an amount in U.S. dollars. Once both tasks are accomplished, the user can click on the Compute button, the Clear button, or the Quit button. Clicking on the Compute button results in the conversion of the U.S. dollar amount to the equivalent amount in the selected currency. Clicking on the Clear button resets the currency selection, removes the country flag, resets the U.S. dollar amount, the equivalent currency amount, and the associated label. Clicking on the Quit button ends the application.

![](img/7c7320dd48da670d4f4cad64e5051f36_351_0.png)

Figure 19.1 Currency converter GUI.

To test a GUI application, begin by identifying all the user input events and all the system output events (these must be externally visible and observable). These are listed in Table 19.1 for the currency conversion program.

Figure 19.2 contains a high-level, mostly complete view of the application. States are externally visible appearances of the GUI. The Idle state, for example, occurs when the application is started, and no user input has occurred (see Figure 19.1). It also occurs after a click event on the Clear button. The U.S. dollar Amount Entered state occurs when the user has entered a dollar amount and done nothing

Table 19.1 Input and Output Events for the Currency Conversion Program

| Input Events | | Output Events | |
|---|---|---|---|
| ip1 | Enter U.S. dollar amount | op2.5 | Display ellipsis |
| ip2 | Click on a country button | op3 | Indicate selected country |
| ip2.1 | Click on Brazil | op3.1 | Indicate Brazil |
| ip2.2 | Click on Canada | op3.2 | Indicate Canada |
| ip2.3 | Click on European Community | op3.3 | Indicate European Community |
| ip2.4 | Click on Japan | op3.4 | Indicate Japan |
| ip3 | Click on Compute button | op4 | Reset selected country |
| ip4 | Click on Clear button | op4.1 | Reset Brazil |
| ip5 | Click on Quit button | op4.2 | Reset Canada |
| ip6 | Click on OK in error message | op4.3 | Reset European Community |
| | | op4.4 | Reset Japan |
| op1 | Display U.S. dollar amount | op5 | Display foreign currency value |
| op2 | Display currency name | op6 | Error msg: must select a country |
| op2.1 | Display Brazilian reals | op7 | Error msg: Must enter U.S. dollar amount |
| op2.2 | Display Canadian dollars | op8 | Error msg: must select a country and enter U.S. dollar amount |
| op2.3 | Display European Community euros | op9 | Reset U.S. dollar amount |
| op2.4 | Display Japanese yen | op10 | Reset equivalent currency amount |

![](img/7c7320dd48da670d4f4cad64e5051f36_352_0.png)

Figure 19.2 High-level finite state machine.

else. The other states are similarly named. Notice that the Country Selected state is really a “macro state” that refers to one of the four countries selected. This state is shown in more detail in Figure 19.3. The annotations on the transitions refer to the abbreviations of the input and output events listed in Table 19.1. Even this little GUI is surprisingly complex. We can suppress some of the

![](img/7c7320dd48da670d4f4cad64e5051f36_352_1.png)

Figure 19.3 Detailed view of select country state.

![](img/7c7320dd48da670d4f4cad64e5051f36_353_0.png)

Figure 19.4 StateChart of the currency controller application.

complexity by using artificial input events such as ip2: Click on a country button. Notice that the artificial input events ip2 and the artificial output events op2, op3, and op4 greatly simplify the high-level finite state machine in Figure 19.2. Several events are missing, particularly click events on the Clear and Quit buttons. These can occur in any state; showing them results in a very cluttered diagram.

Figure 19.3 contains a detailed view of the internal behavior of the Select Country state, in which an exclusive–or relationship among the country buttons is maintained. The more detailed view in Figure 19.3 replaces the artificial input and output events with the corresponding multiple actual events; however, Figure 19.3 is incomplete. The annotations for the transitions between Brazil and Japan, and the transitions between Canada and European Community are not shown. Also, neither Figure 19.2 nor Figure 19.3 shows all the events that might occur in each state, especially clicking on either the Clear or Quit buttons.

Readers familiar with the StateChart notation will recognize the elegant way such repetitive complexity can be represented with that notation. Figure 19.4 expresses the high-level view of Figure 19.2 more completely. Notice that the transitions from the Executing state to the In Storage state show that the user input ip6 to quit the application and the operating system “End Application” event can occur in any state internal to the Executing state. Similarly, the Clear input event (ip4) can occur from any state inside the unnamed state.
