
programming is not necessary, although we have an example which requires solving a linear program. All the chapters are built around specific examples, with the exception of Chapter 1, which provides an overview of the entire modeling framework, and Chapter 7, where we pause and use the first six chapters to illustrate some important principles.

The presentation should not require mathematics beyond what would be expected in a first course on probability and statistics. This said, the book is centered on showing how to describe sequential decision problems using notation that is precise enough that it can be the basis of computer software.

Python modules accompany most of the chapters; these modules were written around the modeling framework that runs throughout the book. At the same time, any software package that simulates a sequential decision problem, regardless of how it is being solved, can be translated directly into the modeling framework we use. For this reason, we encourage readers to look at any piece of notation as a variable in a computer program.

### 1.1 Getting started

Sequential decision problems can always be written as

*decision, information, decision, information, decision,...*

Each time we make a decision we incur a cost or receive a contribution or reward (there are many ways to measure performance). Decisions are made with a method that we are going to refer to as a *policy*. A major goal that is a central focus of this book is to design effective policies that work well over time, in the presence of the uncertainty of information that has not yet arrived.

Sequential decision problems are ubiquitous, arising in virtually every human process. Table 1.1 provides a sample list of fields, with examples of some of the decisions that might arise. Most of these fields probably have many different types of decisions, ranging in complexity from when to sell an asset or to adopt a new web design, to choosing the best drug, material, or facility to design, to managing complex supply chains or dispatching a fleet of trucks.

Even more challenging than listing all the types of decisions is identifying the different sources of uncertainty that arise in many applications. Human behavior, markets, physical processes, transportation networks, energy systems and the broad array of uncertainties that arise in health hint at the diversity of different sources of uncertainty.

As this book is being written, humanity is struggling with the spread of variations of COVID-19. Dealing with this pandemic has been described as “mind-bogglingly complex,” [USA Today, Sept 8, 2020] but this is really a byproduct of a failure to think about the problem in a structured way. We are going to show the reader how to break down problems into a series of basic components that lead to practical solutions.

Our approach starts by identifying some core elements such as performance metrics, decisions, and sources of uncertainty, which then lead to the creation of a mathematical model of the problem. The next step is usually (but not always) to implement the model on the computer, but there are going to be many problems where the process of building a computer model is impractical for any of a number of reasons. For this reason, we are also going to consider problems where we have to test and evaluate ideas in the field. To improve performance, we need to first learn how to make good decisions over time (this is how we control the system). Then, we turn to the design of the system.

At this time, the academic community has not adopted a standard modeling process for sequential decision problems. This is in sharp contrast with the arena of static, deterministic optimization problems which have followed a strict framework since the 1950s (Equations (1.1) - (1.3) represent a sample of this framework). Our modeling process is based on the presentation in Powell (2022), which is a book aimed at a technical audience that is primarily interested in developing and implementing models on the computer.

By contrast, this book is aimed at a broader audience that is first and foremost interested in learning how to think about sequential decision problems. It uses a teach-by-example style that focuses on communicating the modeling process which we feel can be useful even without

### Table 1.1: A sample of different fields and choices that need to be made within each field (adapted from Powell, 2022).

| Field | Questions |
| :--- | :--- |
| Business | What products should we sell, with what features? Which supplies should you use? What price should you charge? |
| Economics | What interest rate should the Federal Reserve charge given the state of the economy? What levels of market liquidity should be provided? |
| Finance | What stocks should a portfolio invest in? How should a trader hedge a contract for potential downside? |
| Internet | What ads should we display to maximize ad-clicks? Which movies attract the most attention? When/how should mass notices be sent? |
| Engineering | How to design devices from aerosol cans to electric vehicles, bridges to transportation systems, transistors to computers? |
| Public health | How should we run testing to estimate the progression of a disease? How should vaccines be allocated? Which population groups should be targeted? |
| Medical research | Which molecular configuration will produce the drug which kills the most cancer cells? What set of steps are required to produce single-walled nanotubes? |
| Supply chain management | When should we place an order for inventory from China? Which supplier should be used? |
| Freight transportation | Which driver should move a load? What loads should a truckload carrier commit to move? Where should drivers be domiciled? |
| Information collection | Where should we send a drone to collect information on wildfires or invasive species? What drug should we test to combat a disease? |
| Multiagent systems | How should a large company in an oligopolistic market bid on contracts, anticipating the response of its competitors? |
| Algorithms | What stepsize rule should we use in a search algorithm? How do we determine the next point to evaluate an expensive function? |

ultimately creating computer models. Central to our approach is the creation of a mathematical model that eliminates the ambiguity when describing problems in plain English. For readers who are interested in developing computer models, notation is the stepping stone to writing software. However, we are going to primarily use mathematical notation to create clarity when describing a problem, even if the reader never intends to write a line of code.

Our presentation proceeds as follows:

- Chapter 1 provides a light introduction to the universal modeling framework, illustrated using two inventory problems (a simple one, and one that is slightly more complex), followed by a brief discussion of modeling uncertainty. It then provides an introduction to the four classes of policies that cover every method for making decisions.
- Chapters 2-6 each describe a specific sequential decision problem to illustrate the modeling framework using a teach-by-example style. These applications were chosen to bring out each of the four classes of policies.
- Chapter 7 returns to the universal modeling framework in more detail. A much more careful discussion is given of the four classes of policies as well as different types of state variables, using the examples in Chapters 2-6 to provide context.
- Chapters 8-14 provide additional examples, using more complex settings to illustrate more advanced modeling concepts, covering both uncertainty modeling (in particular the modeling of electricity prices in Chapter 8) and a rich set of policies.

The application chapters (2-6 and 8-14) all follow the same outline. They can be covered in any order, keeping in mind that the applications in Chapters 2-6 are simpler and were chosen to illustrate each of the four classes of policies. Readers interested in specific modeling topics (such as state variables, modeling uncertainty, or seeing different examples of policies) may skim chapters, jumping directly to the topics that interest them.
