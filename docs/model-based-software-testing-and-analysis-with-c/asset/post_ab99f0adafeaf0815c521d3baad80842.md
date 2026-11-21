
## Model-Based Software Testing and Analysis with C#

JONATHAN JACKY
MARGUS VEANES
COLIN CAMPBELL
WOLFRAM SCHULTE

This page intentionally left blank

## Model-Based Software Testing and Analysis with C#

This book teaches model-based analysis and model-based testing, important new ways to write and analyze software specifications and designs, generate test cases, and check the results of test runs. These methods increase the automation in each of these steps, making them more timely, more thorough, and more effective.

Using a familiar programming language, testers and analysts will learn to write models that describe how a program is supposed to behave. The authors work through several realistic case studies in depth and detail, using a toolkit built on the C# language and the .NET framework. Readers can also apply the methods in analyzing and testing systems in many other languages and frameworks.

Intended for professional software developers, including testers, and for university students, this book is suitable for courses on software engineering, testing, specification, or applications of formal methods.

**Jonathan Jacky** is a Research Scientist at the University of Washington in Seattle. He is experienced in embedded control systems, safety-critical systems, signal processing, and scientific computing. He has taught at the Evergreen State College and has been a Visiting Researcher at Microsoft Research. He is the author of _The Way of Z: Practical Programming with Formal Methods_.

**Margus Veanes** is a Researcher in the Foundations of Software Engineering (FSE) group at Microsoft Research. His research interests include model-based software development, validation, and testing.

**Colin Campbell** has worked on model-based testing and analysis techniques for a number of years in industry, for companies including Microsoft Research. He is a Principal of the consulting firm Modeled Computation LLC in Seattle (www.modeled-computation.com). His current interests include design analysis, the modeling of reactive and distributed systems, and the integration of components in large systems.

**Wolfram Schulte** is a Research Area Manager at Microsoft Research, managing the FSE group, the Programming Languages and Methods (PLM) group, and the Software Design and Implementation (SDI) group.

## Model-Based Software Testing and Analysis with C#

Jonathan Jacky
University of Washington, Seattle

Margus Veanes
Microsoft Research, Redmond, Washington

Colin Campbell
Modeled Computation LLC, Seattle, Washington

Wolfram Schulte
Microsoft Research, Redmond, Washington

CAMBRIDGE UNIVERSITY PRESS

CAMBRIDGE UNIVERSITY PRESS
Cambridge, New York, Melbourne, Madrid, Cape Town, Singapore, São Paulo
Cambridge University Press
The Edinburgh Building, Cambridge CB2 8RU, UK
Published in the United States of America by Cambridge University Press, New York
www.cambridge.org
Information on this title: www.cambridge.org/9780521886550
© Jonathan Jacky, Margus Veanes, Colin Campbell, and Wolfram Schulte 2008

This publication is in copyright. Subject to statutory exception and to the provision of relevant collective licensing agreements, no reproduction of any part may take place without the written permission of Cambridge University Press.
First published in print format 2007

- ISBN-13 978-0-511-36784-7 eBook (NetLibrary)
- ISBN-10 0-511-36784-8 eBook (NetLibrary)
- ISBN-13 978-0-521-88655-0 hardback
- ISBN-10 0-521-88655-4 hardback
- ISBN-13 978-0-521-68761-4 paperback
- ISBN-10 0-521-68761-6 paperback

Cambridge University Press has no responsibility for the persistence or accuracy of urls for external or third-party internet websites referred to in this publication, and does not guarantee that any content on such websites is, or will remain, accurate or appropriate.

## Contents

- Preface xi
- Acknowledgments xv
- I Overview
- I Describe, Analyze, Test 3
- 1.1 Model programs 4
- 1.2 Model-based analysis 5
- 1.3 Model-based testing 7
- 1.4 Model programs in the software process 8
- 1.5 Syllabus 11
- 2 Why We Need Model-Based Testing 13
- 2.1 Client and server 13
- 2.2 Protocol 14
- 2.3 Sockets 15
- 2.4 Libraries 15
- 2.5 Applications 20
- 2.6 Unit testing 23
- 2.7 Some simple scenarios 25
- 2.8 A more complex scenario 27
- 2.9 Failures in the field 28
- 2.10 Failures explained 29
- 2.11 Lessons learned 29
- 2.12 Model-based testing reveals the defect 30
- 2.13 Exercises 31
- 3 Why We Need Model-Based Analysis 32
- 3.1 Reactive system 32
- 3.2 Implementation 34
- 3.3 Unit testing 41
- 3.4 Failures in simulation 44
- 3.5 Design defects 46
- 3.6 Reviews and inspections, static analysis 47
- 3.7 Model-based analysis reveals the design errors 47
- 3.8 Exercises 52
- 4 Further Reading 53
- II Systems with Finite Models
- 5 Model Programs 57
- 5.1 States, actions, and behavior 57
- 5.2 Case study: user interface 59
- 5.3 Preliminary analysis 61
- 5.4 Coding the model program 64
- 5.5 Simulation 70
- 5.6 Case study: client/server 72
- 5.7 Case study: reactive program 82
- 5.8 Other languages and tools 92
- 5.9 Exercises 93
- 6 Exploring and Analyzing Finite Model Programs 94
- 6.1 Finite state machines 94
- 6.2 Exploration 99
- 6.3 Analysis 106
- 6.4 Exercise 114
- 7 Structuring Model Programs with Features and Composition 115
- 7.1 Scenario control 115
- 7.2 Features 117
- 7.3 Composition 121
- 7.4 Choosing among options for scenario control 129
- 7.5 Composition for analysis 131
- 7.6 Exercises 136
- 8 Testing Closed Systems 137
- 8.1 Offline test generation 137
- 8.2 Traces and terms 139
- 8.3 Test harness 142
- 8.4 Test execution 146
- 8.5 Limitations of offline testing 147
- 8.6 Exercises 148
- 9 Further Reading 150
- III Systems with Complex State
- 10 Modeling Systems with Structured State 155
- 10.1 “Infinite” model programs 155
- 10.2 Types for model programs 157
- 10.3 Compound values 157
- 10.4 Case study: revision control system 169
- 10.5 Exercises 181
- 11 Analyzing Systems with Complex State 183
- 11.1 Explorable model programs 183
- 11.2 Pruning techniques 186
- 11.3 Sampling 190
- 11.4 Exercises 190
- 12 Testing Systems with Complex State 191
- 12.1 On-the-fly testing 192
- 12.2 Implementation, model and stepper 194
- 12.3 Strategies 199
- 12.4 Coverage-directed strategies 203
- 12.5 Advanced on-the-fly settings 210
- 12.6 Exercises 218
- 13 Further Reading 219
- IV Advanced Topics
- 14 Compositional Modeling 223
- 14.1 Modeling protocol features 223
- 14.2 Motivating example: a client/server protocol 224
- 14.3 Properties of model program composition 241
- 14.4 Modeling techniques using composition and features 245
- 14.5 Exercises 246
- 15 Modeling Objects 247
- 15.1 Instance variables as field maps 247
- 15.2 Creating instances 249
- 15.3 Object IDs and composition 253
- 15.4 Harnessing considerations for objects 254
- 15.5 Abstract values and isomorphic states 256
- 15.6 Exercises 257
- 16 Reactive Systems 259
- 16.1 Observable actions 259
- 16.2 Nondeterminism 261
- 16.3 Asynchronous stepping 264
- 16.4 Partial explorability 265
- 16.5 Adaptive on-the-fly testing 268
- 16.6 Partially ordered runs 272
- 16.7 Exercises 274
- 17 Further Reading 275
- V Appendices
- A Modeling Library Reference 281
- A.1 Attributes 282
- A.2 Data types 292
- A.3 Action terms 306
- B Command Reference 308
- B.1 Model program viewer, mpv 308
- B.2 Offline test generator, otg 311
- B.3 Conformance tester, ct 312
- C Glossary 315
- Bibliography 333
- Index 341

## Preface

This book teaches new methods for specifying, analyzing, and testing software. They are examples of model-based analysis and model-based testing, which use a model that describes how the program is supposed to behave. The methods provide novel solutions to the problems of expressing and analyzing specifications and designs, generating test cases, and checking the results of test runs. The methods increase the automation in each of these activities, so they can be more timely, more thorough, and (we expect) more effective. The methods integrate concepts that have been investigated in academic and industrial research laboratories for many years and apply them on an industrial scale to commercial software development. Particular attention has been devoted to making these methods acceptable to working software developers. They are based on a familiar programming language, are supported by a well-engineered technology, and have a gentle learning curve.

These methods provide more test automation than do most currently popular testing tools, which only automate test execution and reporting, but still require the tester to code every test case and also to code an oracle to check the results of every test case. Moreover, our methods can sometimes achieve better coverage in less testing time than do hand-coded tests.

Testing (i.e., executing code) is not the only assurance method. Some software failures are caused by deep errors that originate in specifications or designs. Model programs can represent specifications and designs, and our methods can expose problems in them. They can help you visualize aspects of system behavior. They can perform a safety analysis that checks whether the system can reach forbidden states, and a liveness analysis that identifies dead states from which goals cannot be reached, including deadlocks (where the program seems to stop) and livelocks (where the program cycles endlessly without making progress). Analysis uses the same model programs and much of the same technology as testing.

This book is intended for professional software developers, including testers, and for university students in computer science. It can serve as a textbook or supplementary reading in undergraduate courses on software engineering, testing,
