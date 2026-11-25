we saw above with the variable lifegood. These questions routinely have five possible responses from strongly disagree to strongly agree. A Likert scale is composed of a set of these agree/disagree questions. One way to create a Likert scale is first to create a provisional score from the responses of the set of agree/disagree questions. Then look at the 'extreme' respondents – individuals with lowest and highest values – and cut out any variables where the extreme respondents provide similar answers. Why? Because variables (or questions) where extreme responders are the same are not contributing to our understanding of a concept.

Let's try doing a basic Likert scale using the smoking and drugs survey data from earlier. We will combine four similar variables to develop a 'life happiness' scale. The questions asked respondents how much they agreed or disagreed with the statements 'have a good life (lifegood)', 'life is just right' (liferight), 'have what I want in life (lifewant)', and 'life is going well' (lifewell). All four variables have five possible responses: 1 = 'strongly agree', 2 = 'agree', 3 = 'neither agree nor disagree', 4 = 'disagree', 5 = 'strongly disagree'. We will first combine them by adding them together and then compare the extreme respondents to see whether any of the four variables do not differentiate between respondents. Let's call this new variable lifehappy.

```
drugs$lifehappy <- drugs$lifegood + drugs$liferight + drugs$lifewant + drugs$lifewell
table(drugs$lifehappy)
```

4   5   6   7   8   9   10  11  12  13  14  15  16  17  18
1578 749 760 709 868 539 375 267 276 158 128 117 94 56 50
19  20
34  42

We see that our new variable lifehappy goes from 4 (which means pupils responded '1' for each question) to 20 (which means pupils responded '5' for each question). Now let's check whether any of the four variables we used does not perform well in separating out respondents. There are a variety of ways we could do this, but let's tackle the problem in a very simple manner by visually comparing the extreme responses across the four variables that made up lifehappy. We will subset() our data to keep only the extreme observations from lifehappy, and we will keep the four variables that made up lifehappy. We want to change the print option from the default, so that R will return all of our observations. We do this with the command options(max.print=9999), which tells R to print up to 9999 rows in the Console window. We then just type the name of our subsetted data (extreme) and R provides the observation number and values for the four variables we kept.'

```
extreme <- subset(drugs, drugs$lifehappy==4 | drugs$lifehappy==20,
                      select=c(lifegood:lifewell))
options(max.print=9999)
extreme
```

We want to quickly scan through the output to see if in any of the four variables the extreme respondents have the same values. For example, we check whether observations that have 1s for all of the variables except one variable and observations that have 5s for all of the