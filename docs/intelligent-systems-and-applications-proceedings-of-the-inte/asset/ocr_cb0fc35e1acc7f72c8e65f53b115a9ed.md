- \( FREQ_p \) denotes the rating frequency from users of article \( p \).

We first determine \( N \), a suitable number of ratings that we have to collect to predict the article score. Choosing a larger \( N \) gives us more ratings to predict the score; however, more time is needed to collect more ratings of an article. During emergencies, we care more about the decision speed in this speed-accuracy trade-offs; therefore, we aim choose a smaller \( N \) to derive an acceptable prediction accuracy. We study the proportion of thumb-ups and thumb-downs of the first \( N \) ratings and that of the complete ratings of an article. We select the smallest \( N \) that yields high correlations (\( \rho > 0.8 \)) between the proportion of thumb-ups and thumb-downs in the first \( N \) ratings and that in the complete ratings. We next investigate the relationships between the score of an article and the rating metrics (\( TUP \), \( TDP \), and \( FREQ \)). Based on the above relationships, we develop a prediction model to forecast the score of each article.

# 3.2 Opinion Leaders Selection

To identify authors who act as opinion leaders on the social forum, we list 3 methodologies to assess the influence of each author as follows.

+   1. **By in-degrees.** We define one comment from author \( x \) to the article posted by author \( y \) as a directed edge \( \alpha = (x, y) \), and let \( \tau(\alpha) \) as the terminal vertex of edge \( \alpha \). The in-degrees of every author \( v \) of this network is denoted as

\( in.degree_v = |\alpha : \tau(\alpha) = v| \quad (2)\)

+   2. **By author's index.** The score of article \( p \) and the index of author \( v \) are defined as:

\( SCORE_p = TUC_p - TDC_p \quad (3)\)

\( index_v = \sum_{p \in v} SCORE_p \quad (4)\)

+   3. **By normalized author's index.** The normalized index of author \( v \) who has posted \( s \) articles is denoted as:

\( index.norm_v = \frac{\sum_{p \in v} SCORE_p}{s} \quad (5)\)

During a social movement, the government and organizations are all seek to disseminate information fast and accurate online. The above methodologies quantify each author's influence with different metrics; we consider the officials could choose suitable approaches to identify opinion leaders which comply with their expectations.