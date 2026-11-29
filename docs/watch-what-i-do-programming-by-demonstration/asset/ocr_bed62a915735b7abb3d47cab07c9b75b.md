symbol for the subsequence. Exits to different chains are represented by rules whose context begins with an action from the chain and includes the entire subsequence. Thus, if the subsequence contains any branching structures, Metamouse must learn a separate exit rule for each path.

# A note on speed

Since Metamouse analyzes each user action immediately, it runs the risk of introducing delays that interrupt the flow of work. The slowest operations are: solving constraints (exponential in the number of variables to be altered); finding touch relations on the current object (linear in the number of objects); identifying variables (linear in the number of object references in the entire history trace); specializing a rule (bounded by the maximum context length, which is the length of the history trace, times the number of rule occurrences to be checked); and matching actions (linear in the number of classes). Classifying constraints requires applying less than 20 rules that execute in constant time. During our experiments, run on a Sparc II workstation, with drawings that contained less than a dozen objects, no delays were observed, even when solving constraints.

We ran a user study to find out whether people who had nothing to do with Metamouse's design really could teach it. We measured time to perform tasks with and without Basil's help, gave users a written test of how well they understood the system, and had them fill out an "ease-of-use" questionnaire. We also videotaped users as they worked with Metamouse and interviewed them about specific problems they had. In the event, we found the qualitative data more useful than the quantitative, and we opted to end the trials after 4 pilot and 3 experimental subjects, as we found the anecdotal evidence for the need to enhance Metamouse quite overwhelming by then.

# Experimental design

We designed the experiment as a set of case studies [Cohen 89] to focus on problems individual users uncovered in a controlled scenario. All subjects read a one-page manual (Figure 1) and performed the same tasks in the same order. We chose subjects non-randomly from three distinct professional groups.

We asked our users to perform six tasks at least three times each: first without Basil's help, then with it, and once again without. We compared the times to