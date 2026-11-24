```
public void TrainInstar(BasicNetwork network,
INeuralDataSet training)
{
```

To perform the instar training we make use of the TrainInstar class.

```
int epoch = 1;
ITrain train = new TrainInstar(network, training, 0.1);
for (int i = 0; i < 1000; i++)
{
train.Iteration();
app.WriteLine("Training instar, Epoch #" + epoch);
epoch++;
}
```

The training causes winning neurons to consolidate their wins. This encourages diffraction in the amount the output neurons creates and helps the network to better group the input data. We limit the training to 20 iterations. There is no reported error, so it is necessary to simply choose how long you would like to train the network.

# Outstar Training

The outstar training is essentially a simplified version of backpropagation. However, it is much simpler because there are no hidden layers with which to contend. The outstar training occurs in the TrainOutstar method. This method is shown here.

```
public void TrainOutstar(BasicNetwork network, INeuralDataSet training)
{
```

The outstar training occurs inside of the TrainOutstar class. Here we specify a learning rate of 1% and provide training data.

```
int epoch = 1;
ITrain train = new TrainOutstar(network, training, 0.1);
```