Now, once the ML.NET tools are installed, we can start using them to build an ML model.

# # Using ML.NET to create your first ML model

We will start by creating a folder for our ML model. Then, we will download a training dataset from which we can build our model off. We will use a well-known dataset that is frequently used for such purposes. It can be obtained via the following URL:

+   https://archive.ics.uci.edu/ml/machine-learning-databases/00331/sentiment%20labelled%20sentences.zip

Then, once the zip file is downloaded, we can copy the yelp_labelled.txt file from the archive into the folder that we have just created. This text file contains tab-separated data where the first column contains input, and the second column contains the so-called label. In machine learning, the label is the value that the model produces based on the input data. In this case, we have two integer values representing the sentiment of the sentence. Here, 1 represents positive sentiment, whereas 0 represents negative sentiment.

Once we have copied the file into the folder, we can run the following command from inside the folder:

```
mlnet classification --dataset "yelp_labelled.txt" --label-col 1 --has-header false --train-time 60
```

We are choosing classification as our task, and the file that we have just copied as the training dataset. We are saying that the second column (the column with an index of 1) is our label column. We are telling the model that the data has no header and that the first row should be treated as data. We are setting the training time to 60 seconds. The more time we give it—the more accurate our model will be.

While the training process is running, the console will show us what training algorithms are evaluated, how long it has spent evaluating each algorithm and what the accuracy of each algorithm is. The accuracy is based on how many sentences