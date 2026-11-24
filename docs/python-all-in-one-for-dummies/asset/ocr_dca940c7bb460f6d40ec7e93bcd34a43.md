# Variety

Photos and images are different data types from temperature and humidity or location information. In a sense, the information is concentrated in, say, temperature and more smeared out in images. Photos are sophisticated data structures that are hard to interpret and harder still for machines to classify correctly. As we demonstrate in Book 7, a computer has a shot at distinguishing a cat from a dog, but try to throw a baby Yoda into the picture and the computer doesn’t have the context to know what the baby Yoda is. The computer has only the context (or, in other words, the training) to tell apart a cat or a dog. Computer vision and interpretation are tough problems.

![](bbox=[0.18, 0.3, 0.23, 0.36])

Consider voice for a minute. Amazon’s Alexa is very good at translating voice to text but not as good at assigning meaning to the text. One reason is the lack of context (environmental factors such as social cues, tone, and body language), but another reason is the many ways that people ask for things, make comments, and so on. Alexa (and Amazon) is keeping track of all the queries and then doing data science on them to find the types of things that people are asking for and the variety of ways they ask for them. All that information gathering could be for nefarious reasons, but it could also be to build a system that better serves the consumer.

Data science has a much better chance of identifying patterns when the voice has been translated to text because text is easier to search and analyze than audio. However, in this translation, a lot of information about tone of voice, emphasis, and so on is lost.

# Velocity

Velocity refers to how fast the data is changing and how fast it is being added to the data piles. Facebook users upload about 1 billion pictures a day, so in the next couple of years Facebook will have more than 1 trillion images. Facebook is a high-velocity dataset. A low-velocity dataset (changing slowly) might be the set of temperature and humidity readings from your house in the last five years. Needless to say, high-velocity datasets require different techniques than low-velocity datasets.

# Managing volume, variety, and velocity

The management of volume, variety, and velocity is a complex topic. Data scientists have developed many methods for processing data. The three “three Vs” describe the dataset and give you an idea of the data parameters. The process of gaining