
unique to the commits within a repository. The commit information shows the author, the time and the date. The time zone “-0500” means it is the Eastern Time of the United States because it is 5 hours behind the Greenwich Mean Time (GMT). The commit messages are also shown here: the first message is “Initial commit” and the second message is “say hello to Yung-Hsiang”.

The git commit command takes a snapshot of a file and this snapshot is stored on the local computer. This is helpful because it is possible to roll back to an earlier version. However, this snapshot is not shared with collaborators. As shown in Figure 12.4, the git push command modifies the file at github.com and now this snapshot can be seen by collaborators.

```
$ git push
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 8 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 451 bytes | 451.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github.com:gkthiruvathukal/book-demo-repo.git
   0db495b..f7d619e  main -> main
```

The output contains a lot of information. In most cases, you do not need to worry about the details. The latest content of the file is stored on both the local computer and at github.com. If the local computer is damaged or stolen, it is easy to retrieve the files from github.com. If you have a brand new computer, you will use git clone the entire repository from github.com. If you accidentally delete a file in your computer, you can git checkout that particular file from github.com. You can git checkout only if you have git commit before. Without git commit, it is not possible to retrieve the file. It is recommended that you do git commit often. If you delete a file (using git rm) and change your mind, you can use git reset before git checkout to retrieve the most recent file.

This chapter has provided some commonly used git commands. Many more commands allow git to perform complex tasks needed for creating complex software projects developed by hundreds of people. Readers are encouraged to learn more features needed for their software projects.

### 12.6 Problems

#### 12.6.1 git commit and git push

Explain the differences between git commit and git push.

#### 12.6.2 Revert to an earlier version

The output of the git command on page 134 has “[main f7d619e]”. How can it be used to revert to this version? Please show the git command.

#### 12.6.3 When to commit?

How often should a developer use git commit?

#### 12.6.4 When to clone?

How often should a developer use git clone?

#### 12.6.5 Recover deleted file

A developer accidentally deleted a file. What command can recover this file?

## Part II

## Recursion

![](img/53ef1200f60fbd6d474acc5e9724d107_170_0.png)

Taylor & Francis Group

http://taylorandfrancis.com

## Chapter 13

### Concept

Recursion is everywhere in our daily lives. For example, every person has parents and grandparents; they have their parents and grandparents. Take two mirrors and make them face each other: An object between the two mirrors appears over and over again, smaller and smaller. A tree’s trunk is divided into main branches. Each branch is further divided into smaller branches. Smaller branches are divided into twigs and eventually leaves. Recursion is everywhere around us and is also part of every person. Recursion is one of nature’s ways for solving many complex problems.

Recursion has three essential properties: (1) _Recurring patterns_. The examples above describe some recurring patterns: a person, the person’s parents, and their parents. (2) _Changes_. Recursion does not merely mean repeating. A person is younger than their parents, and they are younger than their parents. In the two mirrors, images become smaller. For a tree, branches become thinner. Each step of a recurring pattern has a characteristic change. (3) _Terminating condition (or conditions)_. The recursive pattern eventually stops. A family tree stops at the youngest member that has no child. The images in the facing mirrors will become smaller and eventually invisible. When a branch eventually becomes leaves, the pattern stops.

Recursion can be a strategy for solving problems using a concept called _divide and conquer_: Divide a complex problem into smaller problems and solve (conquer) the smaller problems. This works when the smaller problems are related to the larger problem. Recursion uses the following steps: (1) Identify the argument (or arguments) of a problem; (2) Express the solution based on the arguments; (3) Determine the simple case (or cases) when the problem becomes easy enough and can be solved; (4) Derive the relationships between the complex case (or cases) and the simpler case (or cases).

Many introductory books treat recursion superficially, giving one or two examples without explaining why recursion can be useful and how to use recursion to solve problems. As a result, many people find recursion mysterious. To fill this gap, this book gives many examples that explain how to use recursion to solve problems.

### 13.1 Select Balls with Restrictions

#### 13.1.1 Balls of Two Colors

There are unlimited red (R) and blue (B) balls in a bag. A game selects _n_ balls under the restriction that two adjacent balls must not be both red. The order matters: The selections RB and BR are considered different. The question is how many different ways can the balls be selected? This problem can be solved recursively by applying the four steps: (1) _Identify the argument of the problem_: For this problem, the number of balls, _n_, is the argument. (2) _Express the solution based on the arguments_: Let _f_(_n_) be the answer: the number of ways to select the n balls under the restriction. (3) Determine the simple case when the problem is easy: If only one ball is selected, there are two options: R or B. Thus, f(1) is 2. If only two balls are selected, there are three options: RB, BR, and BB. Therefore, f(2) is 3. Please notice that RR is not allowed. (4) Derive the relationships between the complex cases and the simpler cases: If there are n balls (n > 2), the first ball can be R or B. There are exactly two choices for the first ball. Figure 13.1 (a) shows the two different scenarios in the selection of the second ball. If it is B, the remaining n - 1 balls have f(n - 1) options because a blue ball does not impose any restriction on the second ball. If the first ball is R, then the second ball must be B and the remaining n - 2 balls have f(n - 2) options. Based on this analysis, f(n) = f(n - 1) + f(n - 2).

![](img/53ef1200f60fbd6d474acc5e9724d107_172_0.png)

FIGURE 13.1: To decide f(n), consider the options for the first ball. (a) Two colors. (b) Three colors.

#### 13.1.2 Balls of Three Colors

The problem can be extended to balls of three colors. There are unlimited red (R), green (G), and blue (B) balls. Two adjacent balls cannot be both red. The orders matter: RB and BR are different selections. How many options can n balls be selected? If the first ball is G or B, the remaining n - 1 balls have f(n - 1) options. If it is R, the second ball must be G or B and the remaining n - 2 balls have f(n - 2) options. When n is one, there are three options: (1) R, (2) G, and (3) B. When n is two, there are eight options, (1) R G, (2) R B, (3) G R, (4) G G, (5) G B, (6) B R, (7) B G, and (8) B B; R R is an invalid option. What is the number of options for n balls when n > 2? To solve this problem, let f(n) be the answer. We already know that f(1) = 3 and f(2) = 8. When n > 2, consider the options for the first ball. Figure 13.1 (b) shows three scenarios:

- If the first ball is G, then the second ball can be any of the three colors. There is no further restriction for the remaining n - 1 balls. Thus, there are f(n - 1) options for the remaining n - 1 balls.
- Likewise, if the first ball is B, then the second ball can be any of the three colors. There is no further restriction for the remaining n - 1 balls. There are f(n - 1) options for the remaining n - 1 balls.
- If the first ball is R, then there are two scenarios:
  - If the second ball is G, then the third ball can be any of the three colors. There is no further restriction for the remaining n - 2 balls. Thus, there are f(n - 2) possible sequences for the remaining n - 2 balls.
  - If the second ball is B, then the third ball can be any of the three colors. There is no further restriction for the remaining n - 2 balls. Thus, there are f(n - 2) options for the remaining n - 2 balls.

Thus, the relationships are:

$f(n) = 2f(n - 1) + 2f(n - 2), \text{if } n > 2.$ (13.1)
