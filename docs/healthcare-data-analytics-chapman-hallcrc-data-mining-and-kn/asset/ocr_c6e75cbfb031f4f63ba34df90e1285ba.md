and true negative (TN) when the concept absent in the document is not found by the system.

Precision = \frac{TP}{(TP + FP)} (7.2)
Recall = \frac{TP}{(TP + FN)} (7.3)
F - measure = \frac{2PR}{(P + R)} (7.4)
Overgeneration = \frac{FP}{(TP + FP)} (7.5)
Undergeneration = \frac{FN}{(TP + FN)} (7.6)
Error = \frac{(FN + FP)}{(TP + FN + FP + FN)} (7.7)
Accuracy = \frac{(TP + TN)}{(TP + FN + FP + TN)} (7.8)
Fallout = \frac{FP}{(FP + TN)} (7.9)

# 7.3.4 Informatics for Integrating Biology and the Bedside (i2b2)

The Informatics for Integrating Biology and the Bedside (i2b2) is one among the National Institutes of Health (NIH) funded National Center for Biomedical Computing (NCBC) (http://www.bisti.nih.gov/nbcb/) for developing a scalable informatics framework to bridge clinical research data and basic science research data. The integration is helpful for better understanding of the gene bases of complex diseases and the knowledge facilitates the design of targeted therapies for individual patients with diseases having genetic origins. The i2b2 is intended to serve various groups of clinical users including (1) clinical investigators who are interested to use the software available within i2b2, (2) bioinformatics scientists who wants the ability to customize the flow of data and interactions, and (3) bioinformatics software developers who involve in the development of new software capabilities that can be integrated easily into the computing environment [72].

The 2010 i2b2/VA Workshop on Natural Language Processing Challenges for clinical text focused on three major tasks namely, (1) concept extraction task (2) assertion classification task for assigning assertion tasks for medical problem concepts, and (3) relation classification task for assigning relation types that exist between medical problems, tests, and treatments. Furthermore, i2b2 and VA provided an annotated reference standard corpus for all three tasks. There were 22 systems for concept extraction, 21 for assertion classification, and 16 for relation classification developed and presented in the workshop. The concepts extraction task was considered as an IE task to identify and extract the text corresponding to patient medical problems, treatments, and tests present in the corpus. The assertion classification was expected to classify the assertions made on the concepts as being present, absent or possible, conditionally present in the patient under certain circumstances, hypothetically present in the patient at some future point, and mentioned in the patient report but associated with other patient. The relation classification task was designed to classify relations between pairs of standard concepts present in a sentence. In general, the systems showed that ML approaches could be augmented with rule-based or pattern-based systems in determining the concepts, assertions, and relations [97].