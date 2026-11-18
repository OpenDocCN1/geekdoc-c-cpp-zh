# Estimation and Evaluation of Body Language in a Presentation Scenario Using RGBD Data

Yi-Chieh Wu and Wen-Hung Liao

Department of Computer Science, National Chengchi University, Taipei, Taiwan

{matywu, whliao}@gmail.com

Abstract. In this research, we capture body movements, facial expressions, and voice data of subjects in the presentation scenario using RGBD-capable Kinect sensor. The acquired videos were accessed by a group of reviewers to indicate their preferences/aversions to the presentation style. We denote the two classes of ruling as Period of Like (POL) and Period of Dislike (POD), respectively. We then employ three types of image features, namely, animation units (AU), skeletal joints, and 3D face vertices to analyze the consistency of the evaluation result, as well as the ability to classify unseen footage based on the training data supplied by 35 evaluators. Finally, we develop a prototype program to help users to identify their strength/weakness during their presentation so that they can improve their skills accordingly.

Keywords: Body language; RGBD Kinect sensor; performance evaluation; audio-processing.

# 1 Introduction

Many factors influence the attention and emotion of audience during a presentation. As a spectator, we rely on visual and audio cues to evaluate the performance of a presenter. The visual part is highly related to body language, in which non-verbal communication is involved.

Previous studies on body language are most qualitative. In this paper, we propose to employ RGBD sensor to capture the movement patterns of the presenter and use machine learning techniques to appraise his/her performance. A web-based scoring system has been set up. 12 pre-recorded videos using Kinect sensor are presented to 35 non-expert reviewers. The reviewers are prompted to use intuition to evaluate the performance of the presenter as quickly as possible. The results of the assessment in a specific period are classified as Period of Dislike and Period of Like, aka POD/POL. They are used to guide the extraction of features in a temporal segment, which are believed to be related to the appraisal outcome.

With the labeled data, we wish to address and respond to the following three issues in this research: