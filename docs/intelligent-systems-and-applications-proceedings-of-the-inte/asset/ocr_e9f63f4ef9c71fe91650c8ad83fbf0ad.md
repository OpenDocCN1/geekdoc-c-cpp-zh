In order to address the above issues, we investigate the user behaviors on the largest bulletin board system in Taiwan during the Sunflower movement, a large protest happened in Taiwan from March to April, 2014. We study the variations of the number of articles during the movement. Also, we propose to predict the impact of each article on the social forum based on the first few ratings given by commenters. We crawl a total of 20,932 articles and 814,478 comments posted by users on the bulletin board system during the Sunflower event. From the dataset, we establish a prediction model to verify our proposal. We also compare 3 methodologies for identifying opinion leaders, by the in-degrees of authors, by the indexes of authors, and the normalized indexes of authors. From the above investigation, we suggest an approach to figure out efficient channels for spreading information during emergencies.

+   Our contributions in this paper are described as follows:
+   1. We observe significant variations in the number of articles when emergent events happened.
+   2. We develop a model to quantify and predict the impact of each article by its first 8 ratings given by commenters.
+   3. We compare methodologies to assess each author's influence to identify opinion leaders on the social forum.

The remainder of this paper is organized as follows. We review the background of the Sunflower movement and discuss related works in Section 2. In Section 3, we propose our methodologies to predict article impacts and to identify opinion leaders on the social forum. We introduce our study target and summarize the dataset we collected in Section 4. From the dataset, in section 5 we develop a model to predict the impact of each article based on the first 8 ratings; we also compare methodologies for identifying opinion leaders on the social forum. We conclude our research in Section 6.

# 2 Background and Related Works

# 2.1 Sunflower Student Movement

The Sunflower Movement was a protest occurred in Taiwan during March 18 to April 10, 2014. The movement mainly protested the content of the Cross-Strait Service Trade Agreement (CSSTA) between Taiwan and China and the review process of the agreement. The first major event of this movement happened at about 21:00 on March 18. About 2 hundred students climbed into the Legislative Yuan and occupied the congress building. The protesters had stayed in the building for 23 days and left the building at April 10.

The second major event occurred at about 19:30 on March 23. Some protesters left the Legislative Yuan and headed to the Executive Yuan. After hours, thousands of protesters occupied the building and the square of the Executive Yuan. The government started the eviction at about 00:00 on March 24. A total of 174 people were injured and 36 people were arrested during the event¹.