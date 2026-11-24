Next, the training data is balanced so that there are at most 3,000 of each tree type. The data has considerably more of one tree types than others. This decreases training time, and also prevents one tree type from saturating the weight matrix with its patterns. The balanced tree data is written to the file **balance.csv**. There is no need to balance the evaluation data. The evaluation data is meant to be what the neural network faces after it is trained. We want to do nothing to “stage” the evaluation data.

Once the data has been balanced it must be normalized. The data is still in raw form in the **balance.csv** file. At this point the data has been pared down, but it is still in the same form as was in the original **covtype.data** file. The normalized data is written to the **normalized.csv**. This is the file that will be used to train the neural network. The **DataNormalization** object is also saved to the **forest.eg** file. The **forest.eg** file is an Encog XML persistence file. Encog persistence will be covered in Chapter 7. The exact process that was used to normalize each field will be covered later in this chapter when the source code to the forest example is reviewed.

Now that the files have been generated, the neural network is ready to train. Training will be covered in the next section.

# Training the Network

There are two methods provided for training. The first is simple console-mode training. For console training you must specify how long you would like the neural network to train in the **Constant.cs** file. There is a constant named **TRAINING_MINUTES** that specifies how long to train the network. The default is 10 minutes, however you can change it to any number you like. Longer training times will produce better results. You can see the setting here.

```
/// <summary>
/// How many minutes to train for (console mode only)
/// </summary>
public const int TRAINING_MINUTES = 10;
```

To begin console-mode training the following command should be used.

```
ConsoleExamples ForestCover train
```