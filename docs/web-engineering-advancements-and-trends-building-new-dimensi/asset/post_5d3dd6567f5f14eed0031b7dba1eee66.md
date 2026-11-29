
### Figure 3. Block diagram of emotion recognition process

![](img/cb34da926220bc9a2225f5ac7bf373c8_184_0.png)

using the neural network method and this result is sufficient based on a human recognition rate done on the same experiment data.

Once we have dealt with the above issues, we come out with an emotion recognition process as shown in Figure 3. Basically this part extracts the emotion content of the speech received from the transmitting user and recognizes it. In addition to emotion, we also identify the voice loudness level of the speech so that it can be used to control the opening of the mouth shape on the facial images later on.

First, the continuous human voice would be chopped into 2 second speech and undergo pre-processing where it is normalized by its maximum amplitude and the d.c. component is removed. Next, it will go through a feature extractor process where the sample is segmented into 25 msec frames with a 5 msec overlap. LPC analysis is then carried out on these series of frames and the outputs are the 14 LPC coefficients, first reflection coefficient, and energy of the underlying speech segment and energy of the prediction error. Using these outputs, the remaining parameters are determined in the next stage. Speech duration is determined by first classifying the speech frames as voiced or unvoiced using the prediction error signal by simply setting a threshold. The first frame that is classified as voiced will mark the beginning of the speech period. After the beginning of the speech period, if the frame is classified as unvoiced for few consecutive frames, the speech is decided to be ended. The length of the speech period is calculated to get the speech duration. The pitch period for each frame that lies within the speech period is calculated using the cepstrum of the voiced prediction error signal. If an abrupt change in the pitch period is observed, that period is compared to previous pitch periods, and then low-pass filtered (or median filtered) to smooth the abrupt change. With the perturbation in the pitch, jitter is then calculated using pitch perturbation order 1 method, which is obtained by taking the backward and forward differences of perturbation order zero. All the calculation is developed using MATLAB with the use of speech processing and synthesis toolbox (Childers, 1999).

It should be noted that the features extracted so far are based on frame-by-frame basis. As a result, for each sample, it might have many sets of features depending on the number of frames that lie within the speech period of that particular sample. Since we need to standardize the entire sample to have only one feature set, the average of each feature over the frame size is calculated for each sample. The final feature set (FS) for sample n (s_n), consisting of 18 elements is given as

FS for s_n = (e_n, a_{n1}, a_{n2}, a_{n3} ... a_{n14}, f_{n1}, f_{n2}, j_n) (1)

On the other hand, a copy of the chopped digital speech will be sent to the voice loudness level detector to detect the loudness level. The outputs of this emotion recognition process are emotion code (from the neural network) and voice loudness code (from the voice loudness detector).

processor will make necessary conversions on the received emotion code and voice loudness code to match the ID range for that image. Accordingly, the ID number is sent to the image database, and the image with a matching ID retrieved from the database is then displayed. This image database by default consists of 24 images of female models and 24 images of male models. For each model, the images consist of six basic emotions and each emotion has four levels of voice presented by the opening of mouth shape. In addition we also include different eye shapes which are generated randomly among the four levels.

## Facial Expression Reconstructor

Figure 4 shows the process involved in facial expression reconstructor. First, the code processor will process the emotion code and voice loudness code and convert it to the equivalent image ID used in the database. The code conversion would also depend on which image the user would like to use represented by the model ID.

For the first prototype of this system, we have used Microsoft Access for the image database and Visual Basic is used as its interface. For each images stored in the database, there is a unique ID tagged to it. The ID is generated sequentially by the system automatically whenever an image is uploaded into the system. Before starting the conversation, the user must first choose which image to be used (for example, male or female model) and once the image is selected, the code

### Figure 4. Block diagram of facial expression reconstructor process

![](img/cb34da926220bc9a2225f5ac7bf373c8_185_0.png)

## System Interface

Figure 5 shows the main interface of the facial expression reconstructor system. It consists of a display displaying the facial expression images and buttons for the user to select which model to be used, such as a male or female model. If they click on the “Male” button, the image of male model will be used. Similarly, when they click on the “Female” button, the female image will be displayed, as shown in Figure 5.

In addition to the prestored male and female model, users can also use their own images by using the “Upload own Image” button. When a user clicks on it, a second interface that is shown in Figure 6 will pop up. It has the buttons that show the name of the users that already have their own images uploaded and stored in the system. For new users who want to upload their own image, they can type in their name or any name that will represent them. This will act as the name of the folder which will store all the 24 images of the person. Then users can start to upload their own images which consist of all the six basic emotions which are happiness, sadness, anger, disgust, fear, and surprise with four levels each. The user must have all the 24 images in order to have a complete set of images. At this section, once the user chooses, for example “happy level 1,” it will pop up a dialog box and the user will search and upload the appropriate image and see it. Each of the newly uploaded images will be tagged accordingly with an image ID. After all the 24 images are completely uploaded, users have to click on the “Save as” button for the final step. This is the part where all the images will be put under the folder that has been created and the image ID range for this image name will be recorded and saved for future use. Once this is done, the user can use it by selecting the name from the “uploaded images” box.

### Figure 5. Main interface of facial expression reconstructor

![](img/cb34da926220bc9a2225f5ac7bf373c8_186_0.png)

### Figure 6. Interface for uploading new image

![](img/cb34da926220bc9a2225f5ac7bf373c8_186_1.png)

ence the way emotions are expressed. Then, we asked acting students to utter the same utterance 10 times, each for different emotional states and also in neutral voice as a reference.

## EVALUATIONS

- 2. Listening test

## Preliminary Evaluations

The emotionally loaded voice samples are then randomized and each sample is repeated three times within short intervals followed by a 30 second pause. The series of stimuli are presented via headphones to 50 naive listeners to evaluate the emotional state within seven categories: happiness, sadness, anger, fear, disgust, surprise, and not recognizable emotional state.

There are three preliminary evaluations conducted in the process of completing our first prototype. The details of the evaluations are discussed in the next subsections.

### PE II

### PE I

The main objective of this evaluation are to select good quality of emotional voice samples for our voice database. The samples would later be used for training and testing our neural network model for emotion recognition. The second objective is to see how accurate a person can recognize the emotion content in a speech by just listening to the speech/voice. The result of this human recognition rate will be used as a guide for the recognition rate expected to be achieved by our recognition system later on. The evaluation involves two steps:

- 1. Image collection

- 1. Collecting voice sample

For this purpose we have selected three male models and three female models. The facial expressions of the six basic human emotions, which are happy, sad, angry, surprise, disgust, and fear, portrayed by each model are captured, focusing from the neck and above. The background used is a blank white wall with natural daylight so that the model image is clear and focused. The size of images taken are 1000x1600, using a Sony Cyber shot digital camera. The images are then cropped and resized to 6x4 inches size.

Four short sentences frequently used in everyday communication that could be expressed in all emotional states without semantic contradictions are chosen as the utterance. The sentences are: “Itu kereta saya” (In Malay language), “That is my car” (In English), “Sekarang pukul satu” (In Malay language), and “Now is one o’clock” (In English). Two languages are used for the utterance because we want to compare the emotional parameters for both languages and determine how much difference in language could influ-

- 2. Viewing test

All the images are randomized and presented to 20 assessors consisting of 10 males and 10 females
