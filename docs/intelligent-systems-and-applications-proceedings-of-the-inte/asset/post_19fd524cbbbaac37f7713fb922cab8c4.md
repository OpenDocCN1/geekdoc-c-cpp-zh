
![](img/207b1156b3e1975e9436d1783250becc_639_0.png)

Fig. 2. The pressed flower AR cards for 2013 Mother's Day

![](img/207b1156b3e1975e9436d1783250becc_639_1.png)

Fig. 3. The pressed flower AR cards for 2014 Mother's Day

## 5 URSA Light

With the prevalence of smart devices, creative elements are often the cause of significant success to increase the ease of manipulation in developing APPs, smart phones, tablets or micro-controller, and lighting control automation. Nowadays we all feel free in house appliances due to it being a highly reliable means for electric switches, same with a smart phone or tablet as to control the lamp brightness and color. It is very convenient for the disabled and also provides colorful effects in any space. Although colored light has been available in the market, it is relatively rare to control at home. There are many advantages to manipulate with a full color APP on account of its instant check system for whatever switches on room lights and its energy savings. It is also helpful for seniors. For example, the use of remote control device for smart house appliance can reduce the burden on their knees for stair steps. As for the young people, smartphone devices are essentially fashionable. They might enjoy using remote control lighting with smart device; changing the color and brightness. Hence, using an APP to control light offers lots of fun at home.

The URSA light was designed in 2012 as shown in Fig. 4. The symbol of URSA is a company name because the URSA light is co-designed by engineers work in URSA and us. Three components of a URSA light are a microcontroller, a RGB LED driver circuit, and a Bluetooth IC. In order to add a highly quality resource in the arts, we make a full-color URSA light, with bamboo plating and tissue paper painting, controlled by an APP running from smart phones as shown in Fig. 5. It is interesting to explore the interface between arts and engineering pupils for co-designing URSA lights. Participants in different fields, when pooled, can learn from each other.

![](img/207b1156b3e1975e9436d1783250becc_640_0.png)

Fig. 4. The URSA Light

![](img/207b1156b3e1975e9436d1783250becc_641_0.png)

Fig. 5. Bamboo light with tissue paper painting

## 6 Conclusions

In this work, we had discussed the design and implementation of three artworks for digital arts. Two years of related curriculum on the subject of Bamboo QR code, Pressed Flower AR, and URSA Light develop mature teaching equipments. Since arts cultivation has essential role to contemporary education, these artworks initiate participants into the aesthetic qualities in their design, as well as the knowledge of ICT technology. Bamboo QR code can offer cultural ambience more than to transmit messages. Aside from scanning and touching, it represents a unique advertising mark and a visual highlight for all ages. Most of shops in the town Jhushan own their Bamboo QR code as a sign for tourist attraction. In addition, pressed flower AR contributes cultural value to help participants learn digital arts. The skills of pressed flower AR offer a variety of floral patterns and involve 3D animation and APPs design. As to URSA Light design, participants understand better how to implement control circuits and to write programming for wireless communication applications.

If the future of the research for the artworks is reliable, two directions of the design with information and communication technologies for digital creativity bode well for this future. They are as follows.

- Visualization: our works for digital arts is to combine crafts with the use of augmented reality. The use of collaborative design for art workers and engineer creates interactive effects of artworks and 3D animation.
- Functionality: combine the sensor with crafts. For example, the bend sensor sends information to the microcontroller when bamboo is forced to bend. The concept can be used as a bamboo chair to determine whether someone is sitting on it.

## References

- 1. Gao, L., Liu, Q., Jiang X.: The Design and Implementation of the Online Shopping System for Digital Arts. In: 2010 Ninth International Symposium on Distributed Computing and Applications to Business Engineering and Science (DCABES), pp. 414-416, Hong Kong (2010)
- 2. Liyan, G.: Study of Digital Arts in College Art Education Curriculum Resources. In: 2011 IEEE 3rd International Conference of Communication Software and Networks (ICCSN), pp. 770-773, Xi'an (2011)
- 3. Nishimura, K., Suzuki, Y., Tanikawa, T., Naemura, T., Aizawa, K., Hirose, M.: Report of the Exhibition: “Digital Public Art in HANADA AIRPORT “AIR HARBOR” - Technology Meets Air: A Sensation of a New World.” In: 16th International Conference on Virtual Systems and Multimedia (VSMM), pp. 45-50, IEEE press, Seoul (2010)
- 4. Oh, J., Shi, C.: Interactive Human: Seen Through Digital Art. In: 2013 International Conference on Culture and Computing (Culture Computing), pp. 188-189, IEEE press, Kyoto (2013)
- 5. Santorineos, M., Zoi, S., Dimitriadi, N., Chen C.: Towards Defining a Suitable Environment for Teaching Digital Arts: The Delphous Experiment. In: Seventh IEEE International Conference on Advanced Learning Technologies, pp. 819-821, Niigata (2007)

## News Event Detection Using Random Walk with Restart

Lun-Chi Chen, I-En Liao, Chi-Hao Chen

Department of Computer Science and Engineering
National Chung-Hsing University
Taichung City, Taiwan

lunchi0124@gmail.com, ieliao@nchu.edu.tw, g101056040@mail.nchu.edu.tw

### Abstract.

News dataset is one of the most abundant data source for recording any event happening around people. For news event detection, people usually need to collect the related news to explore major events manually. To explore major events in large news datasets is difficult due to the amount of data grows quickly with the rapid development of the Web and also an article of news with un-structured data. How to discover events from unstructured-like articles has become an important problem. In this paper, we propose an event detection algorithm based on five-dimensional named entity feature and random-walk with restart to achieve event detection in news articles with unstructured data. The first part of this algorithm is to categorize news term into five predefined named-entity by exploring the Web page of Wikipedia in order to generate more distinctive features of each news article. The second one is to aggregate the news articles by the similarity between news articles using random-walk with restart clustering algorithm. The experimental results show that the proposed algorithm is indeed effective. Especially it is also demonstrated that this algorithm provides better event detection quality than other approaches in terms of the ability of handling multi-event news articles.

### Keywords:

Random Walk with Restart, News Event Detection, Named Entity, Clustering

### 1 Introduction

Copious news stories are published constantly to record events pertaining to people or place. The majority of news media used to report news data comprises unstructured data, such as text, videos, audio files, and photographs. Detecting the topic and classifying stories into the same event or category based on the news data sets is difficult. Typically, people still explore major events by collecting related news manually.

Detecting major events from among a huge amount of news information is challenging. In recent years, because of the prevalence of computers and the Internet, people can freely and rapidly search for and issue required information. Because traditional printed media, such as books, newspapers, magazines, news, and policy propaganda, have been digitalized to disseminate information, the diversity and amount of digital information has increased dramatically, leading to the era of big data. However, because the content of news articles is not structuralized, identifying the meaning of news content remains difficult.

A problematic task is determining how to select a news story that truly interests a news seeker from among a vast and highly diversified big data set [1]. Considering that copious news information is produced, scholars have deliberated how to effectively classify abundant data to select a suitable topic or event, thereby improving the efficiency of news event collection, and how to enable readers to search for news articles with similar content or the same topic based on one news story.

Topic detection and tracking (TDT) research pertains to automatically identifying useful information hidden within a huge amount of temporal streaming data. TDT, which is an unsupervised learning method used to identify potentially useful information from among abundant broadcast news media, is subdivided into the five categories of story segmentation, topic detection, new event detection, link detection, and topic tracking. This paper focuses on the topic detection category. The objective of topic detection is to detect information relevant to a new topic using given data, and then agglomerate the articles related to the new topic.

A common problem in topic detection performed using clustering is that a document may encompass several events or topics [2]. However, because of clustering algorithm limitations, the document can only be classified as a single event, and other events will be undetected. Event summarization may also be inadequate because of document information is insufficient. For example, an article discussing the relationship between global warming and the technology industry development pertains to climate and technology topics. However, if the article can only be classified as relating to one specific topic, the classification result cannot reflect the other topic.

Research on document feature extraction has primarily investigated how to extract words from a document, which is typically composed of numerous words, many of which only function to increase sentence fluidity and are therefore insignificant to the document topic. If all the words in a document are regarded as features included in the calculation, calculating to compare document similarity may be time consuming and produce incorrect comparison results because of the noisy words. Thus, if the most representative features of a document can be determined, the time required and complexity of subsequent calculation can be effectively reduced. In addition, the quality of feature extraction influences the precision of document similarity comparison, topic detection, and topic association. Therefore, determining how to extract effective and representative features is vital. The most crucial topics related to extracting keywords are deciding which words can be used as representative keywords and how to select these words, which should be adequately weighted according to degree of importance. Common methods and concepts include word frequency [7], word co-occurrence, and proper noun detection [13].

Word frequency involves calculating the frequency with which a word appears in a document; words that appear frequently are given large weights. The advantage of this approach is the little calculation required; a researcher only must calculate a word’s frequency within a document, and need not perform other calculations. However, when the critical words occur in a document infrequently, or when a document
