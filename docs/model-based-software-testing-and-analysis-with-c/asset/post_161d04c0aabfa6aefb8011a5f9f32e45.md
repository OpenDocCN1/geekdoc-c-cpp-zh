
![](img/7e12713effe728945bb223d2587b52e8_76_0.png)

Figure 5.1. Newsreader Topics page in Withtext mode.

sometimes, an infinite number. A scenario is a collection of runs that are pertinent to some particular situation or purpose, such as a test suite. A scenario model program defines a scenario; it can execute all of the runs of the scenario, but no others. A scenario model program often has a small collection of runs; sometimes, just one. Usually a model program only models a subset or slice of the implementation's features. Usually a model program represents the implementation at a level of abstraction where many details are omitted or simplified.

## 5.2 Case study: user interface

We make our first model program very simple, so we can explain the process of writing it in great detail, showing the reason for every step. We will pick up the pace in the examples to come.

For our first model program we model the user interface for a Web-based news-reader, where users select a "group" (news about a particular subject), and can then read and post messages about topics in that group.

When the users first select a group, they see a list of message excerpts, each with a title line indicating the topic (Figure 5.1). By clicking on the View titles only link, they can select an alternate page that just shows a list of topics (so more topics fit on the screen, Figure 5.2). On first viewing, the topics are sorted by the date of the most recent message about that topic. Users can click on the link Sort by date of

comp.software.testing
all aspects of testing computer systems

| Topic | Date |
| --- | --- |
| Performance Testing a Chat Application | 2:18 pm |
| DSN-2006 Call For Contributions | 1:51 pm |
| Testing with no Requirements ???? | 1:16 pm |
| Software Testing | Aug 7 |
| GUI testing using capture and playback | Aug 7 |
| How to trace fixed bug in test case? | Aug 6 |
| How to report bugs in software testing? | Aug 6 |
| Need help in Performance Testing | Aug 5 |
| Can anybody explain me | Aug 5 |
| QA Podcast | Aug 4 |
| Testing Methods | Aug 3 |
| If a query which types of errors occur | Aug 2 |
| Automated Test Scripts | Aug 2 |

Figure 5.2. Newsreader Topics page in TitlesOnly mode.

Topic in comp.software.testing
Testing with no Requirements ????

**Benny Profane Jul 28, 2:19 pm**

Has anyone had a similar experience to the one some of my testers are having in a government job?

It goes like this. They are being asked to test this and that software product, but no testing policy or requirements are given.

What are these poor souls supposed to test for? What THEY think is important?

The way I am approaching is this:

Some tech leads and architects are remiss in their duty to provide proper requirement specifications, policy, and other guidance for the tasks they require

Figure 5.3. Newsreader Messages page.

first message to sort topics in that order instead. From any of these pages, the user can click on a topic title to see the list of messages about that topic (Figure 5.3; this figure just shows the first message, the others appear when the user scrolls down). From the message list, users can click on the group name link to return to the list of topics. When they do, the topic list appears the same as when last seen; any previous selections regarding message excerpts and sort order are still in effect.

## 5.3 Preliminary analysis

Writing a model program always begins with a preliminary analysis where we decide on the purpose of the model, choose the features to include in the model, select the level of abstraction, identify the actions, write some sample traces, and identify the state variables.

During preliminary analysis we study the implementation. Depending on what is available, we might study the implementation’s requirements and design documents, or inspect its API or its code. In this example, we just observe its behavior.

### 5.3.1 Decide on the purpose

Modeling is a goal-directed activity; every model program has a purpose. We write a model program in order to answer some questions about the implementation (by testing or analysis). We have to formulate those questions before we can see how to write the model program.

In this example, our questions arise from the observation that the newsreader presents several kinds of pages that can be formatted in various styles, and several options for selecting pages and styles. Our questions are: What options are available when a particular page and style is displayed? What page and style appears when the user selects a particular option?

Our questions guide testing and analysis. To create a test suite, we express the questions this way: Are the intended options made available for each particular page and style? Does the intended page and style appear when each particular option is chosen? To perform liveness analysis, we ask: Is every option available (on some page)? Can every page and style be made to appear (by choosing some sequence of options)? Are there any deadlocks (pages with no options) or livelocks (pages from which other pages cannot be reached)? To perform safety analysis, we ask: Are the options that are available on each page the ones that should be there? Is it possible to request some combination of page and style that doesn’t make sense?

### 5.3.2 Select the features

We usually do not model a large system with a single model program. Instead, we select a subset of related features that comprise a self-contained package of functionality. A large implementation can be covered by several small model programs that represent different subsets of features. Choose a feature subset that makes a reasonable work assignment. For example, a tester would choose a collection of features that would be covered by a typical test suite. The chosen subset of features is sometimes called a slice (of the implementation's complete feature set).

For this example, we choose a very small subset of newsreader features: the screens, styles, and options described in Section 5.2. This is an unusually small collection of features for a model program that we chose to make this example brief.

### 5.3.3 Choose a level of abstraction

Even when we limit ourselves to a subset of features, we do not consider every implementation detail in that subset. We must decide which details to include in the model program; other details can be omitted or greatly simplified. This is called abstraction; our choice of which details to include defines the level of abstraction. A lower level shows more detail, and results in a larger, more complex model program. A higher level shows less detail, and results in a smaller, simpler model program. Working at a higher level of abstraction is easier because there is less information to deal with. You should always write your model program at the highest level of abstraction that achieves your purpose (that can answer the questions you have formulated). Much of the skill in modeling is understanding what can be left out in order to achieve the right level of abstraction.

We use three kinds of abstraction. Data abstraction deals with variables. A higher level of data abstraction uses fewer variables, fewer values for those variables, and simpler data types. Data abstraction is our primary technique for finitizing models: we replace a potentially “infinite” collection of values with a (usually small) finite collection. Behavioral abstraction deals with statements and methods. A higher level of behavioral abstraction uses fewer statements or methods, where each statement or method in the model program represents more behavior in the implementation. Environmental abstraction deals with control structure. A higher level of environmental abstraction removes control structure, leaving it to the tool or the environment to choose which methods to execute at run time. In other words, environmental abstraction replaces control structure with nondeterminism.

In this example we choose a high level of data abstraction where the variables only represent the kind of page that is displayed and its style. We do not represent the page contents (the topics and messages). We choose a high level of behavioral abstraction where each action in the model program represents a large amount of implementation behavior. Each action represents both the selection of an option that causes a new page (or a different page style) to appear, and the appearance of that page.

In every model program, we use the same high level of environmental abstraction. There is no main method, nor any other control structure that determines the sequence in which actions occur (methods are called). Instead, the model program has enabling
