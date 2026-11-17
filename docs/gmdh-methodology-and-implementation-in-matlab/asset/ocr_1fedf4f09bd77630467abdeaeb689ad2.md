# Chapter 2

# GMDH MULTILAYERED ALGORITHM

Godfrey C. Onwubolu

This chapter presents the basic GMDH multilayered iteration (MIA) network fundamentals which are well documented in the literature. The main steps for the computations of the GMDH algorithm are then presented. The functions are described as they appear in the zip file hosted on www.worldscientific.com containing the error-free computer code for this GMDH variant: this is the main goal of this chapter. Two examples are solved using the basic GMDH-MIA network: the first one which is easier to model is taken from Farlow’s book [3]; while the second one which is more difficult to model is taken from the author’s laboratory experimental work on tool wear estimation. The results show that the basic GMDH-MIA network is useful for modeling; however, better results could be obtained by including some improvement strategies. Users can modify the code to meet their specific requirements and hence GMDH can become more useful to a wider range of the community involved in inductive modeling.

# 2. GMDH MULTILAYERED ALGORITHMS IN MATLAB

# 2.1. Multilayered Algorithm Networks

The Group Method of Data Handling (or GMDH) was introduced by Ivakhnenko (details are found in [1–6]) as a means of identifying