

## Variety

Photos and images are different data types from temperature and humidity or location information. In a sense, the information is concentrated in, say, temperature and more smeared out in images. Photos are sophisticated data structures that are hard to interpret and harder still for machines to classify correctly. As we demonstrate in Book 7, a computer has a shot at distinguishing a cat from a dog, but try to throw a baby Yoda into the picture and the computer doesn’t have the context to know what the baby Yoda is. The computer has only the context (or, in other words, the training) to tell apart a cat or a dog. Computer vision and interpretation are tough problems.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_450_0.png)

Consider voice for a minute. Amazon’s Alexa is very good at translating voice to text but not as good at assigning meaning to the text. One reason is the lack of context (environmental factors such as social cues, tone, and body language), but another reason is the many ways that people ask for things, make comments, and so on. Alexa (and Amazon) is keeping track of all the queries and then doing data science on them to find the types of things that people are asking for and the variety of ways they ask for them. All that information gathering could be for nefarious reasons, but it could also be to build a system that better serves the consumer.

Data science has a much better chance of identifying patterns when the voice has been translated to text because text is easier to search and analyze than audio. However, in this translation, a lot of information about tone of voice, emphasis, and so on is lost.

## Velocity

Velocity refers to how fast the data is changing and how fast it is being added to the data piles. Facebook users upload about 1 billion pictures a day, so in the next couple of years Facebook will have more than 1 trillion images. Facebook is a high-velocity dataset. A low-velocity dataset (changing slowly) might be the set of temperature and humidity readings from your house in the last five years. Needless to say, high-velocity datasets require different techniques than low-velocity datasets.

## Managing volume, variety, and velocity

The management of volume, variety, and velocity is a complex topic. Data scientists have developed many methods for processing data. The three “three Vs” describe the dataset and give you an idea of the data parameters. The process of gaining insights in data is called data analytics. In the next chapters of this minibook, we focus on gaining knowledge about analytics and learning how to use Python to ask data analytics questions. After doing data science for a few years, you’ll be very good at managing this process.

## Cooking with Gas: The Five-Step Process of Data Science

We generally can break down the process of doing science on data (especially big data) into five steps:

- 1. Capture the data.
- 2. Process the data.
- 3. Analyze the data.
- 4. Communicate the results.
- 5. Maintain the data.

We finish this introductory chapter by talking about each of these steps so that you can get a handle on the flow of the data science process and a feel for the complexity of the tasks.

## Capturing the data

To have something to do analysis on, you must capture data. In any real-world situation, you probably have a number of potential sources of data, such as company records, public databases, or your own gathered data. You inventory them and decide what to include in your project. But before you can know what to include, you have to carefully define your business questions and goals. With well-defined goals, it’s easier to know whether you have achieved them.

If you can, you combine your data sources so that it’s easy to get to the information you need to find insights and build all those nifty reports you just can’t wait to show off to management.

## Processing the data

Processing the data is the part of data science that should be easy but almost never is. Some data scientists spend months massaging and manipulating their data so that they can process and trust it. You need to identify anomalies and outliers, eliminate duplicates, remove records with missing entries (or fill in reasonable values), and determining what data is inconsistent. You need to clean and process your data carefully so that you don’t remove data that’s important to your upcoming analysis work, or introduce bias that will destroy your ability down the line to make good inferences or get good answers. And you do all this without ruining the quality of your data. Data science is still an art.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_452_0.png)

One more data-processing issue to worry about: According to Marketing Week in 2015, 60 percent of consumers provide intentionally incorrect information when submitting data online. (We humbly admit to doing this all the time to online marketing forms and even to political pollsters, especially when we sense a political agenda in the questions. Bad boys we are.)

Even good data scientists have been accused of cherry-picking data while cleaning it to support a hypothesis. You have to be careful in processing your data to maintain the integrity and validity of your analysis. Expect to spend a lot of time completing this step.

Understand that it takes only a small amount of erroneous information to dramatically devalue a database. More food for thought.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_452_1.png)

We hear a lot about ChatGPT and the myriad other programs that are categorized as “generative AI.” These programs are capable of generating text, images or other media by learning the patterns and structures of their input training data. These algorithms are another great addition to our AI toolbox. Two comments about ChatGPT from a data science perspective:

> ChatGPT uses the web and internet for training data. There is a lot of bad and incorrect information feeding into the training set. The long-term implications of this faulty information are unknown.
>
> It occurs to us that as ChatGPT and other AI programs start to generate significant content on the web, which is then used to generate more AI content, aren’t we headed to an even more mediocre web filled with spam? AI reading more AI-generated data also causes ChatGPT generative AI models to become even more mediocre.

## Analyzing the data

By the time you’ve expended all that energy to get to the point of looking at the data to see what you can find, you would think that asking the questions would be relatively simple. It’s not. Analyzing big datasets for insights and inferences or asking complex questions requires the most human intuition in all of data science. Some questions, such as “What is the average money spent on cereal in 2020?” can be easily defined and calculated, even on huge amounts of data. But useful questions, such as, “How can I get more people to buy Sugar Frosted Flakes?” is the $64,000 question.

A question such as that has layers and layers of complexity. You want a baseline of how much Sugar Frosted Flakes your customers are currently buying. That answer should be easy to get. Then you have to define what you mean by more people. Do you mean *more people* or *more revenue*? Change the price to $0.01 per box, and you will have lots more people buying Sugar Frosted Flakes. What you really want is more revenue or, specifically, more profit (profit = price – cost). But the difficult part of the question is how do you motivate people to buy more Sugar Frosted Flakes? And is the answer in the data you have collected?

The hard part of analysis is making sure we’re asking the right question in the right way of the right kind of data.

Analyzing the data requires skill and experience in statistical techniques such as linear and logistic regressions, and finding correlations between different data types by using a variety of probability algorithms and formulas such as Naïve Bayes (cool name!). Although a full discussion of these techniques is beyond the scope of this book, we go through some examples later in this minibook.

### DATA SCIENCE VERSUS DATA ANALYTICS

Currently, *data science* as a technical process refers to the process of working out insights from large datasets of unstructured data. Data science uses predictive analytics, statistics, and machine learning to wade through large amounts of data. *Data analytics* focuses on using and creating statistical analysis for existing sets of data to achieve insights on that data.

With these vague descriptions and the fact that more techniques are being developed to do data analysis on big data (not surprisingly named *big data analytics*), you can see how the two areas are moving closer and closer. At the risk of ridicule from our fellow academics, we would definitely close steps 3–5 of data analytics — analyze the data, communicate the results, and maintain the data — a subset of data science data.

