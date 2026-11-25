
common errors and mistakes – what students often run into when learning data analysis in R. Data analysis is not perfect – it is messy, dirty, at times frustrating. And so only giving you perfect blocks of R code would be dishonest to the practice of data analysis. To this end, I have left in all the warnings, messages, and other stuff that R is likely to spit out at you.

## A FINAL WORD

Every statistics, data analysis, QSS, QM, etc. book is idiosyncratic to the author(s). No one book can do everything, and lecturers and professors will always have different views on what to include and how it should be taught. I have never found a perfect QSS book and I do not pretend this is one either. This book is what I think first-year QSS students should know as producers and consumers of data analysis. I hope you have fun and that the experience motivates you to further study QSS.

## ACKNOWLEDGEMENTS

There are a slew of people to thank and acknowledge for making this book a reality. Most obvious are the great staff at Sage, and particularly Jai Seaman who was willing to take a chance on this Q-Step lecturer. Jai’s assistants, Alysia Owen and Shelley de Jong. I also want to thank the gaggle of reviewers who offered helpful, if not sometimes cutting, feedback and comments through the life cycle of this book. Their comments help round the rough edges and help me focus on what matters for students.

I want to acknowledge the professors who influenced me to make learning fun and were willing to turn potentially dry, boring university courses and degrees into magical experiences. First, Bill Cook and Ron Herzman, whose medieval studies courses came alive, and Joe McCartin, who influenced me to simply be honest and humble as a lecturer. Jeffrey Koch, who helped me realise the dream of going to graduate school for political science. George Rabinowitz, who first introduced me to QSS with the comment when we first met ‘so, you like math’; even though I didn’t. Marco Steenbergen, who taught our introductory statistics courses at UNC and is one of the most approachable methodologists I’ve met. Andrew Gelman, whose multilevel modelling course at Columbia showed me that statistics and data analysis can be fun and quirky in lecturers is a valuable commodity.

I want to thank the numerous students, on both sides of the Atlantic, who were subjected to numerous versions of the materials included in this book. In particular, the Q-Step students at Glasgow where this book was first trialled over the past couple of years. I want to thank the students through the years who always asked the tough questions and were never satisfied with the simple ‘because’ answer. These are the students that make you honest and better at your job.

I want to acknowledge all the colleagues through the years who have shaped my understanding of QSS. Jamie Monogan, Luke Keele, Jeff Gill, Marco Steenbergen, David Kimball, Brady Baybeck, Patrick Wohlfarth, John Patty, Mike MacKuen, Jim Stimson, Andrew Gelman, Mike Ting, Jenny Wolak, Fred Boehmke, Bill Jacoby, Arthur Lupia, John Aldrich, and the Glasgow Q-Step team have all assisted in this journey.

Finally, I want to acknowledge my wife, kids, parents, and in-laws for allowing me the space and time to start and ultimately finish this book.

## ABOUT THE AUTHOR

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_11_0.png)

Brian J. Fogarty is a Lecturer in Quantitative Social Science in the Q-Step Programme at the University of Glasgow. He has taught undergraduate and graduate quantitative methods courses in political and social science for over a decade at universities in the UK and US. Brian’s research and teaching interests include political communication, quantitative methodology, and voting and elections.

## ONLINE RESOURCES

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_12_0.png)

Quantitative Social Science Data with R: An Introduction is supported by a wealth of online resources for both students and lecturers to aid studying and support teaching, which are available at https://study.sagepub.com/fogarty

### **For students**

- **Introduction videos from author Brian Fogarty** offer you the chance to get to grips with key themes and ideas within quantitative social science.
- **Large and small datasets** give you the opportunity to put theory into practice with hands-on experience of using R software on real data.
- **R screencast tutorials** show you first-hand how to use the software and enable you to increase your confidence at your own pace.

### **For lecturers**

- **PowerPoint slides** with key topics, tables and figures from the book are available to download for you to customise and use in your own teaching.
- **Videos** from author Brian Fogarty offer advice on teaching quantitative social science.
- **R exercises** related to the topic of each chapter can be downloaded and used in class or as set questions to test students' understanding.
- **End of chapter R exercises** help you test your understanding of topics and identify areas where you might need extra support.
- **Multidisciplinary case studies** from the SAGE Research Methods platform give you the chance to broaden your knowledge of the subject area.
- **Links to a carefully curated collection of YouTube videos** provide a host of additional sources for you to develop your ability to use R software.
- **Glossary flashcards** allow you to test and review your knowledge of key terms.
- **Real datasets** give students the chance to practice skills they need to master when dealing with quantitative social science data.
- **Links to case studies** from the SAGE Research Methods platform equip you with additional examples for illustrating how quantitative skills are used in real research.

## Chapter Contents

- Layout of this Book
- R Packages
- Additional Resources

## 1

## INTRODUCTION

What is quantitative social science (QSS)? Although it is a mouthful to say, it is probably the most accurate term to describe what we will be doing in this book. Quantitative simply means we are working with numbers, specifically data, and social science is, well, the broad subject that we are studying. So QSS can be considered to be studying social science using numeric data and analysis. We prefer the term QSS to something like social science statistics because the latter communicates certain connotations; in particular, it is 'statistics' that makes the public and students quake in their shoes. Further, QSS is a more generic term for studying social science with data than social science statistics. Different social science subjects and fields use different labels for quantitative social scientists – such as political methodologist, methodologist, or social statistician – and a bit more specific to the type of analysis such as data scientist or psychometrician. But all of these different scientists can be considered to be quantitative social scientists.

More importantly, social science 'methodologists' are increasingly understanding that they need to embrace techniques and methods from all branches of social science and related fields (e.g. statistics, computer science). It is not possible for researchers to only use and focus on methods of their particular field and become tunnel-visioned. Political scientists are not the only ones who use survey research, psychologists are not the only ones who conduct experiments, and geographers are not the only ones who work with spatial data. Therefore, possibly more than ever, these researchers really need to be quantitative social scientists.

QSS is not statistics, not mathematics, and not computer science. The critical, and obvious, difference is that QSS is interested in social science questions first and foremost. QSS is about using, and developing, the best techniques to answer social, economic, political, and policy phenomena of interest. Often statisticians, for instance, often work with social science data, their interests more often lie with applying new techniques and methods to different datasets, and not answering substantive questions with statistics. Computer scientists are more concerned with the speed and efficiency of algorithms than whether the algorithms provide substantive insight into social networks or the sentiment of Twitter posts regarding a particular political party or candidate.

Important for students learning QSS is that not knowing advanced mathematics really does not matter. Knowing maths can help flatten the learning curve, but in this book we are not going to worry about how to find the area under a curve or find the maximum of a function. For those who suffer from 'maths anxiety', you can leave your Xanax at the door. As noted in the preface, what is required for QSS is an interest in using quantitative data to answer social science questions and phenomena; you need to 'like' numbers and data in the most general sense.

Contemporary QSS and this book are not about mathematics and formulae, but about analysing data using computers. There is no way around this. If you do not feel comfortable with using a computer, you may feel overwhelmed trying to learn this material. You do not need to be able to code, but knowing the ins and outs of basic computing, specifically how to download and install software, is important. If you frequently use computers and/or are a digital native, there should be nothing mystifying in this book as regards computing skills. If you only know how to turn on the computer, this book may seem like drinking water from a fire hydrant. However, a key to learning this material is sticking with it, working through it, and persisting at it; in other words, do not give up if you hit a wall or several walls.
