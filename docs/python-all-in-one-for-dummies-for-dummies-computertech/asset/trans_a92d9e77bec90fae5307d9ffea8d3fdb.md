

## Contents at a Glance

### CHAPTER 1: Exploring Artificial Intelligence ......... 355
- AI Is a Collection of Techniques ......... 356
- Current Limitations of AI ......... 363

### CHAPTER 2: Building a Neural Network in Python ......... 365
- Understanding Neural Networks ......... 366
- Building a Simple Neural Network in Python ......... 370
- Building a Python Neural Network in TensorFlow ......... 383

### CHAPTER 3: Doing Machine Learning in Python ......... 393
- Learning by Looking for Solutions in All the Wrong Places ......... 394
- Classifying Clothes with Machine Learning ......... 395
- Training and Learning with TensorFlow ......... 395
- Setting Up the Software Environment for this Chapter ......... 396
- Creating a Machine-Learning Network for Detecting Clothes Types ......... 397
- Visualizing with MatPlotLib ......... 409
- Learning More Machine Learning ......... 413

### CHAPTER 4: Exploring More AI in Python ......... 415
- Limitations of the Raspberry Pi and AI ......... 415
- Adding Hardware AI to the Raspberry Pi ......... 418
- AI in the Cloud ......... 420
- AI on a Graphics Card ......... 423
- Where to Go for More AI Fun in Python ......... 424

## Chapter 1

### Exploring Artificial Intelligence

Artificial intelligence (AI) has been a much-maligned set of words over the past few years. The popular news media tends to take any small advance in AI out of context and proclaims “smart computers are here!” A simple example will suffice to show this point.

In 2017, Facebook engineers programmed two programs to value certain objects more than others (balls, blocks, and such) and then had the two programs, through a rule set and a language like English, negotiate with each other to maximize the acquisition of objects that the programs valued. The programs did not have a “language syntax checker” and because of the way the programs learned (a machine learning technique), the communication between the programs soon became syntactically incorrect English (a good example is when a program wanted something, it would say “I want want” and the program logic decided that if one “I want” is good, then saying many “I want I want I want” should be better).

Of course, the news media reported this as a new language (it wasn’t) and later, when the programs were shut down (because the experiment was finished, a normal thing to do), some pundit decided that the Facebook engineers had shut the programs down right before they had become sentient. Needless to say, this wasn’t the case. Interestingly enough, all these programs are available to download for free, so we better hope that everybody shuts them down before they become sentient.

This chapter introduces you to the concept of AI and describes its limitations. We explore different AI techniques and then give a bit of history to put the current AI revolution in context.

![](img/dcee1ad8be3cf272156328b546ca6285_373_0.png)

> From Dictionary.com, "Artificial intelligence is the theory and development of computer systems able to perform tasks that normally require human intelligence, such as visual perception, speech recognition, decision-making, and translation between languages."

## AI Is a Collection of Techniques

The point of this chapter is to demystify AI and to start to understand just how useful and cool these new AI techniques are. Note that we said "AI techniques" and not just "AI." General "AI," in the sense of how intelligent a person is, does not exist, but we do have a bunch of different algorithms, statistical techniques, and tools that can do some pretty impressive "humanlike" things, such as learning and adapting to the environment.

In this chapter, we show you three of these AI techniques. These are

- Neural networks
- Machine learning
- A TensorFlow classifier with Python

After this, you will become sentient. Oh wait, if you have bought this book, you are already over that threshold. Then, on to Python and AI.

Next, we briefly describe each of the major AI techniques and programs that we go through in the next three chapters.

## Neural networks

Just by the name *neural networks*, you know we're going to be talking about brain cells. Human brains have billions of neurons (approximately 80 billion by some counts) and have roughly 10 times the amount of glial cells (which help neurons communicate and play a role in neuron placement). A real key to understanding how the brain works is connections. Each neuron has many connections with other neurons (up to 200,000 connections for some neurons in the brain), so it is not just the neurons that make people intelligent, it's how they are connected.

## ARTIFICIAL INTELLIGENCE IS THE TECHNOLOGY OF THE FUTURE . . . AND ALWAYS WILL BE . . .

> "What magical trick makes us intelligent? The trick is that there is no trick. The power of intelligence stems from our vast diversity, not from any single, perfect principle."
> —MARVIN MINSKY, THE SOCIETY OF MIND (1987)

John Shovl: I had the honor of having lunch and spending an afternoon with Dr. Minsky in 1983 in Pocatello, Idaho. I was working as a VLSI (very large scale integrated circuit) design engineer at American Micro Systems, a company located in Pocatello, and I had just started my Ph. D. work part-time at the University of Idaho. My first AI class was under my belt, and I was beside myself that Dr. Marvin Minsky from the AI Lab at MIT was coming to Pocatello. I made a few phone calls and managed to get him to meet with two of us who had been in the AI class, for lunch and then an afternoon meeting. Looking back, I am amazed that he would take this kind of time for us, but that was the kind of guy he was.

It was like we were Rolling Stones fans and Mick Jagger was coming to town to spend time with us. Honestly, much as I would like to spend an afternoon with Mick Jagger, I would rather have Dr. Minsky.

I had just finished his book, Artificial Intelligence, and I was bursting with questions about his work. He was very interested in what we had learned from our AI class at the University of Idaho and he was quite complimentary about Dr. John Dickenson, the professor of the AI course, and his choice of subjects. I had a lot of enthusiasm about the topic and was thinking that I might make a career of it. Of all we talked about, I remember one thing clearly. He said (and this is paraphrased), "I started in AI about 20 years ago and I was convinced then that 20 years later we would have true AI. I now think we are still about 20 years off from having true AI."

Well, I remember thinking about that day 20 years later, in 2003, and realizing we still weren't there. At that point, I started wondering whether AI is the technology of the future and always will be. Here I am in 2019, another 16 years later, and we still don't have general AI. But one thing has changed in those 16 years. We now have a bunch of AI techniques, learning and searching techniques, that can do some pretty impressive things and may someday lead to that general AI that Dr. Minsky was talking about. Who knows? It may even take less than 20 years.

Elephants have over 270 billion neurons, but they aren’t nearly as densely connected as human neurons. Robert Metcalfe, the founder of 3Com and an entrepreneur professor at the University of Texas, famously said (referring to Ethernet) that “the value of a telecommunications network is proportional to the square of the number of connected users of the system.” With that squared value of connections coming in, we make up for those missing 200 or so billion elephant neurons by having ours much more densely connected.

However, is it any surprise that elephants have good memories and a complex social system?

AI researchers thought (and were right) that if we could reverse engineer neurons and their connections then we could use this information to construct computer models that could be used to make smarter programs. However, the limitations of the first popular model (Perceptrons) quickly led to general disappointment and the first “AI Winter” (see sidebar).

Over the past 30 years, however, much more information has gone into the development of neural networks and now they are quite useful in a number of ways, including convolutional neural networks and deep learning architectures.

## THE AI WINTER

The term AI Winter was first discussed at the 1984 meeting of the American Association of Artificial Intelligence. Our friend from another sidebar, Dr. Marvin Minsky, warned the business community that enthusiasm for AI had spiraled out of control in the 1980s and that disappointment would certainly follow. Three years after he said that, the multi-billion dollar AI business collapsed. An AI Winter refers to the moment that investment and research dollars dry up. In economic terms, this is called a bubble, much like the dot-com bubble in 1999, the real estate bubble that collapsed in 2007, and the Dutch tulip bulb market bubble in Holland in 1637. Overhype leads to over-expectations, which lead to inevitable disappointment.

This happened in the 2000s again (partially because of the dot-com bubble) and researchers went to great lengths to avoid using the AI term in their proposals and papers. It seems to me that we are again approaching such a bubble, but none of us are anywhere near smart enough to know when winter is coming (pardoning this, Game of Thrones fans). One of the big differences is that a number of AI techniques have moved into the mainstream (read consumer), such as Amazon Alexa and Google Home. So there’s no doubt that some of the current exuberance and investment in AI is irrational, but we have gotten a lot of good tools out of it this time that we can continue to use even when the bubble pops.

