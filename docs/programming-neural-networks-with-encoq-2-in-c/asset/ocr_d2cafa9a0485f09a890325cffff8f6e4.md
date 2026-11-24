```
prune.Process();
encog.Add(Config.MARKET_NETWORK, prune.BestNetwork);
)
```

Once processing is done, the best neural network is saved back to the EG file. The output from the pruning process is shown here.

```
1/2346 : Current: H1=5; Best: H1=5
2/2346 : Current: H1=6; Best: H1=5
3/2346 : Current: H1=7; Best: H1=5
4/2346 : Current: H1=8; Best: H1=8
5/2346 : Current: H1=9; Best: H1=8
6/2346 : Current: H1=10; Best: H1=8
7/2346 : Current: H1=11; Best: H1=8
8/2346 : Current: H1=12; Best: H1=8
...
2338/2346 : Current: H1=42,H2=50; Best: H1=47,H2=6
2339/2346 : Current: H1=43,H2=50; Best: H1=47,H2=6
2340/2346 : Current: H1=44,H2=50; Best: H1=47,H2=6
2341/2346 : Current: H1=45,H2=50; Best: H1=47,H2=6
2342/2346 : Current: H1=46,H2=50; Best: H1=47,H2=6
2343/2346 : Current: H1=47,H2=50; Best: H1=47,H2=6
2344/2346 : Current: H1=48,H2=50; Best: H1=47,H2=6
2345/2346 : Current: H1=49,H2=50; Best: H1=47,H2=6
2346/2346 : Current: H1=50,H2=50; Best: H1=47,H2=6
Best network: H1=47,H2=6
```

As you can see, the best neural network structure found was 47 hidden layer 1 neurons and 6 hidden layer 2 neurons. A larger first layer and smaller second hidden layer are quite common for a potentially optimum hidden layer architecture. The program saved this network to the EG file, and the network is now ready for training.