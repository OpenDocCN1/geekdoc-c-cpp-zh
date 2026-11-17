# # Chapter 11

# ## Temporal Data Mining for Healthcare Data

Iyad Batal
Machine Learning Lab
General Electric Global Research
San Ramon, CA
iyad.batal@ge.com

+   11.1 Introduction .................................................... 379
+   11.2 Association Analysis ............................................ 381
+   11.2.1 Classical Methods ............................................. 381
+   11.2.2 Temporal Methods .............................................. 382
+   11.3 Temporal Pattern Mining ......................................... 383
+   11.3.1 Sequential Pattern Mining ..................................... 383
+   11.3.1.1 Concepts and Definitions .................................... 384
+   11.3.1.2 Medical Applications ........................................ 385
+   11.3.2 Time-Interval Pattern Mining .................................. 386
+   11.3.2.1 Concepts and Definitions .................................... 386
+   11.3.2.2 Medical Applications ........................................ 388
+   11.4 Sensor Data Analysis ............................................ 391
+   11.5 Other Temporal Modeling Methods ................................. 393
+   11.5.1 Convolutional Event Pattern Discovery ......................... 393
+   11.5.2 Patient Prognostic via Case-Based Reasoning ................... 394
+   11.5.3 Disease Progression Modeling .................................. 395
+   11.6 Resources ....................................................... 396
+   11.7 Summary ......................................................... 397
+   Bibliography ......................................................... 398

# ### 11.1 Introduction

Hospitals and healthcare institutions nowadays are collecting large amounts of data about their patients. Utilizing these healthcare data requires developing advanced data mining and analytical capabilities that can transform data into meaningful intelligence. This can have far-reaching consequences on our society. A recent study [4] showed that the incorporation of current healthcare technology, such as automated records and clinical decision support systems led to reductions in mortality rates, costs, and complications in multiple hospitals. The premise is that mining and understanding healthcare data would transform medical care delivery from being reactive to become proactive (i.e., by predicting patients that are prone to medical complications and start treating them as early as possible).

Healthcare data almost always contain time information and it is inconceivable to reason and mine these data without incorporating the temporal dimension. The purpose of this chapter is to