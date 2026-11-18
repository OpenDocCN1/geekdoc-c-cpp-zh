# Dynamic Time Periods Collaborative Filtering Recommendation System based on Contextual Information and Social Network

Jian-Zhong Wu¹, Chi-Fu Hung¹, Chiu-Ching Tuan¹
¹ Graduate Institute of Electronics Engineering,
National Taipei University of Technology, Taiwan
{ Jian-Zhong Wu, Chi-Fu Hung } Graduate Institute of Electronics Engineering, National Taipei University of Technology, Taiwan
Chiu-Ching Tuan, tu101418023@ntut.edu.tw

Abstract. The people interest will often be changed by the dynamic of environment. We proposed the Dynamic Time Periods Collaborative Filtering Recommendation System based on Contextual Information and Social Network (DTPCS), combining user dynamic similarity and contextual information. Through the Community Network, the friends of similar interests could be found by the check-in information. And give different weight value as the intimacy. We considered the changes of user requirements in different contexts, and explore the impact of contextual factors. The different contextual information will give different weight value to be as a basis for recommendation analysis. According to the simulation results, compared to a Top-N recommendation list. According to the simulation results, in recommend error, DTPCS is less than the others about 35 %. In recommend calculation time, DTPCS is less than the others about 32 %. In recommend coverage, DTPCS is more than the others about 27 %.

Keyword:Contextual Information, Community, Collaborative Filtering, Temporal Dynamics, Recommendation System

# 1 Introduction

In recent years, Wireless Communication is growing fast. The Mobile Device is rapidly increasing, related applications of active e-commerce born out. Location-Based Service (LBS) is people often use e-commerce services in life [1]. Therefore, in LBS recommendation system, how to quickly and accurately recommend the correct items to the user is an important research topic [2], [3]. Location-Based Service can combine with social network, for examples: check-in services on the Facebook. In social network, people of similar interests have many communication and interaction [4]. The friends can be divided into: relatives, classmates, colleagues, people who have a common interest in certain things. The recommendations and preferences of the people who you know, it will increase attractive for own psychology [5], [6]. In addition, user's preference can change under different climate contextual. When users