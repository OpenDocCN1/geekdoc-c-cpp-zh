\( M_6 = (\varphi_{20} - \varphi_{02})[(\varphi_{20} + \varphi_{12})^2 - (\varphi_{21} + \varphi_{03})^2] + 4\varphi_{11}(\varphi_{00} + \varphi_{12})(\varphi_{21} + \varphi_{03}) \quad (9) \)

\( M_7 = (3\varphi_{21} - \varphi_{03})(\varphi_{30} + \varphi_{12})[(\varphi_{30} + \varphi_{12})^2 - 3(\varphi_{21} + \varphi_{03})^2] + (3\varphi_{12} - \varphi_{30}) \quad (10) \)
\( (\varphi_{21} + \varphi_{03})[3(\varphi_{30} + \varphi_{12})^2 - (\varphi_{21} + \varphi_{03})^2] \)

According to Eq. (4) to Eq. (10), the similarity of blocks can be measured. Because geometric transform may happen, each corresponding block pair between the key-frames between the query shot and the test ones should be analyzed and then the similarity of the key-frames between the query shot and the test ones can be computed by evaluating the possible block pairs. After obtaining co-similarity matrix, a threshold is issued to filter out impossible block pairs. If the number of similar block pairs between the key-frames is large enough, the matched frame pair will be examined in the second level.

Since these moments are invariant for translation, rotation, and scaling transformations, it is expected that the proposed method can be used for near-duplicate video detection.

# ## 2.3 Feature Extraction and Matching

As mentioned in Section 2.2, each matched frame pair selected in the first level should be further examined in the second level. Since rescaling and insertion operations may happen, it seems not possible to directly measure the similarity between the query frame and the test ones. To deal to the possible operations, a feature point matching algorithm is adopted here. Lowe [13] proposed the concept of SIFT descriptor which has strong resistance in image scaling, rotation and offset. However, the SIFT algorithm is quite time-consuming and seems not suitable in our system. That is why a modified version, SURF (Speeded Up Robust Features) [14], was developed because it has a better performance in terms of execution time and accuracy. Therefore, we utilize the SURF algorithm to detect feature points and find the corresponding pairs between two key-frames.

Though we can use the SURF algorithm to detect features, how to obtain correct feature point pairs may not easily achieved. Here we find the feature point pair by measuring the feature similarity. A feature point pair can be determined if the feature similarity of two feature points is small. Then, after feature extraction, we can obtain lots of feature point pairs between the query frame and the test ones.

# ## 2.4 Similarity Measurement

Though there are many feature point pairs found between the query frame and the test ones, these feature point pairs may not be correct. A similarity measurement is necessary to examine those feature point pairs for measure the spatial similarity between the query and test frames.

It is of no doubt that feature similarity is not enough to determine whether the query frame and the test frame are near-duplicate. In addition to feature similarity, we