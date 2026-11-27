
![](img/7c7320dd48da670d4f4cad64e5051f36_213_0.png)

Figure 12.3 Life cycle with a build sequence.

Quality can be tested. (We like to think that the addition of new code represents progress, not a regression.) Regression testing is an absolute necessity in a series of builds because of the well-known ripple effect of changes to an existing system. (The industrial average is that one change in five introduces a new fault.)

The differences among the three spin-off models are due to how the builds are identified. In incremental development, the motivation for separate builds is usually to level off the staff profile. With pure waterfall development, there can be a huge bulge of personnel for the phases from detailed design through unit testing. Most organizations cannot support such rapid staff fluctuations, so the system is divided into builds that can be supported by existing personnel. In evolutionary development, the presumption of a build sequence is still valid, but only the first build is defined. Based on that, later builds are identified, usually in response to priorities set by the customer/user, so the system evolves to meet the changing needs of the user. The spiral model is a combination of rapid prototyping and evolutionary development, in which a build is defined first in terms of rapid prototyping and then is subjected to a go/no-go decision based on technology-related risk factors. From this, we see that keeping preliminary design as an integral step is difficult for the evolutionary and spiral models. To the extent that this cannot be maintained as an integral activity, integration testing is negatively affected. System testing is not affected.

Because a build is a set of deliverable end user functionality, one advantage common to all these spin-off models is that all yield earlier synthesis. This also results in earlier customer feedback, so two of the deficiencies of waterfall development are mitigated.

### 12.2.2 Specification-Based Life Cycle Models

Two other variations are responses to the “complete understanding” problem. (Recall that functional decomposition is successful only when the system is completely understood.). When systems are not fully understood (by either the customer or the developer), functional decomposition is perilous at best. The rapid prototyping life cycle (Figure 12.4) deals with this by drastically reducing the specification-to-customer feedback loop to produce very early synthesis. Rather than build a final system, a quick and dirty prototype is built and then used to elicit customer feedback. Depending on the feedback, more prototyping cycles may occur. Once the developer and the customer agree that a prototype represents the desired system, the developer goes ahead and builds to a correct specification. At this point, any of the waterfall spin-offs might also be used.

Rapid prototyping has no implications for integration testing; it has very interesting implications for system testing. Where are the requirements? Is the last prototype the specification? How are system test cases traced back to the prototype? One good answer to questions such as these is to use the prototyping cycles as information-gathering activities, and then produce a requirements specification in a more traditional manner. Another possibility is to capture what the customer does with the prototypes, define these as scenarios that are important to the customer, and then use these as system test cases. The main contribution of rapid prototyping is that it brings the operational (or behavioral) viewpoint to the requirements specification phase. Usually, requirements specification techniques emphasize the structure of a system, not its behavior. This is unfortunate, because most customers do not care about the structure, and they do care about the behavior.

Executable specifications (Figure 12.5) are an extension of the rapid prototyping concept. With this approach, the requirements are specified in an executable format (such as finite state machines, StateCharts, or Petri nets). The customer

![](img/7c7320dd48da670d4f4cad64e5051f36_214_0.png)

Figure 12.4 Rapid prototyping life cycle.

completely understood.). When systems are not fully understood (by either the customer or the developer), functional decomposition is perilous at best. The rapid prototyping life cycle (Figure 12.4) deals with this by drastically reducing the specification-to-customer feedback loop to produce very early synthesis. Rather than build a final system, a quick and dirty prototype is built and then used to elicit customer feedback. Depending on the feedback, more prototyping cycles may occur. Once the developer and the customer agree that a prototype represents the desired system, the developer goes ahead and builds to a correct specification. At this point, any of the waterfall spin-offs might also be used.

Rapid prototyping has no implications for integration testing; it has very interesting implications for system testing. Where are the requirements? Is the last prototype the specification? How are system test cases traced back to the prototype? One good answer to questions such as these is to use the prototyping cycles as information-gathering activities, and then produce a requirements specification in a more traditional manner. Another possibility is to capture what the customer does with the prototypes, define these as scenarios that are important to the customer, and then use these as system test cases. The main contribution of rapid prototyping is that it brings the operational (or behavioral) viewpoint to the requirements specification phase. Usually, requirements specification techniques emphasize the structure of a system, not its behavior. This is unfortunate, because most customers do not care about the structure, and they do care about the behavior.

Executable specifications (Figure 12.5) are an extension of the rapid prototyping concept. With this approach, the requirements are specified in an executable format (such as finite state machines, StateCharts, or Petri nets). The customer then executes the specification to observe the intended system behavior and provides feedback as in the rapid prototyping model.

Once again, this life cycle has no implications for integration testing. One big difference is that the requirements specification document is explicit, as opposed to a prototype. More important, it is often a mechanical process to derive system test cases from an executable specification. We will see this in Chapter 15. Although more work is required to develop an executable specification, this is partially offset by the reduced effort to generate system test cases. Here is another important distinction: when system testing is based on an executable specification, we have an interesting form of structural testing at the system level.

## 12.3 The SATM System

In Part IV, we will relate our discussion to a higher-level example, the simple automatic teller machine (SATM) system. The version developed here is a revision of that found in Töpper (1993); it is built around the 15 screens shown in Figure 12.6. This is a greatly reduced system; commercial ATM systems have hundreds of screens and numerous time-outs. The SATM terminal is sketched in Figure 12.7; in addition to the display screen, the terminal includes function buttons B1, B2, and B3, a digit keypad with a cancel key, slots for printer receipts and ATM cards, and doors for deposits and cash withdrawals.

The SATM system is described here with a traditional, structured analysis approach in Figures 12.8 and 12.9. The models are not complete, but they contain sufficient detail to illustrate the testing techniques under discussion. The structured analysis approach to requirements specification is still widely used. It enjoys extensive CASE tool support as well as commercial training and is described in

| Screen 1 | Screen 2 | Screen 3 |
|---|---|---|
| Welcome.<br>Please Insert your<br>ATM card for service | Enter your Personal<br>Identification Number<br>___ ___ ___<br>Press Cancel if Error | Your Personal<br>Identification Number<br>is incorrect. Please try<br>again. |
| Screen 4 | Screen 5 | Screen 6 |
| Incorrect identification.<br>Your card will be<br>retained. Please call<br>the bank. | Select transaction type:<br>balance<br>deposit<br>withdrawal<br>without receipt<br>Press Cancel if Error | Select account type:<br>checking<br>savings<br>Press Cancel if Error |
| Screen 7 | Screen 8 | Screen 9 |
| Enter amount.<br>Withdrawals must be<br>in increments of $10<br>.<br>.<br>Press Cancel if Error | Insufficient funds.<br>Please enter a new<br>amount.<br>Press Cancel if Error | Machine cannot dispense<br>that amount.<br>Please try again. |
| Screen 10 | Screen 11 | Screen 12 |
| Temporarily unable to<br>process withdrawals.<br>Another transaction?<br>yes<br>no | Your balance is being<br>updated. Please take cash<br>from dispenser. | Temporarily unable to<br>process deposits.<br>Another transaction?<br>yes<br>no |
| Screen 13 | Screen 14 | Screen 15 |
| Please put envelope into<br>deposit slot. Your balance<br>will be updated.<br>Press Cancel if Error. | Your new balance is<br>printed on your receipt.<br>Another transaction?<br>yes<br>no | Please take your<br>receipt and ATM<br>card. Thank you. |

Figure 12.6 Screens for the SATM system.

![](img/7c7320dd48da670d4f4cad64e5051f36_216_0.png)

Figure 12.7 The SATM terminal.

![](img/7c7320dd48da670d4f4cad64e5051f36_217_0.png)

Figure 12.8 Context diagram of the SATM system.

![](img/7c7320dd48da670d4f4cad64e5051f36_217_1.png)

Figure 12.9 Level 1 data flow diagram of the SATM system.

numerous texts. The technique is based on three complementary models: function, data, and control. Here, we use data flow diagrams for the functional model, the entity/relationship model for data, and finite state machine models for the control aspect of the SATM system. The functional and data models were drawn with the Deft CASE tool from Sybase Inc. That tool identifies external devices (such as the terminal doors) with lower-case letters. Elements of the functional decomposition are identified with numbers (such as 1.5 for the Validate Card function). The open and filled arrowheads on flow arrows signify whether the flow item is simple or compound. The portions of the SATM system shown here pertain generally to the personal identification number (PIN) verification portion of the system.

The Deft CASE tool distinguishes between simple and compound flows, where compound flows may be decomposed into other flows, which may be compound. The graphic appearance of this choice is that simple flows have filled arrowheads, while compound flows have open arrowheads.

As an example, the compound flow screen has the following decomposition:

```
screen is comprised of
screen1 welcome
screen2 , enter PIN
screen3 wrong PIN
screen4 PIN failed, card retained
screen5 select trans type
screen6 select account type
screen7 enter amount
screen8 insufficient funds
screen9 cannot dispense that amount
screen10 cannot process withdrawals
screen11 take your cash
screen12 cannot process deposits
screen13 put dep envelop in slot
screen14 another transaction?
screen15 Thanks, take card and receipt
```

Figure 12.10 is an (incomplete) entity/relationship diagram of the major data structures in the SATM system: customers, accounts, terminals, and transactions. Good data modeling practice dictates postulating an entity for each portion of the system that is described by data that is retained (and used by functional components). The system needs customer data including each customer's identification and personal account number (PAN); these are encoded into the magnetic strip on the customer's ATM card. We would also want to know information about a customer's accounts, including the account numbers, the balances, the type of account (savings or checking), and the Personal Identification Number (PIN) of the account. At this point, we might ask why the PIN is not associated with the customer and the PAN with an account. Some design has crept into the specification: if the data were as questioned, a person's ATM card could be used by anyone; as it is, the present separation predisposes a security checking procedure. Part of the E/R model describes relationships among the entities: a customer HAS account(s), a customer conducts transaction(s) in a SESSION, and, independent of customer information, transaction(s) OCCUR at an ATM terminal. The single and double arrowheads signify the singularity or plurality of these relationships: one customer may have several accounts and may conduct none or several
