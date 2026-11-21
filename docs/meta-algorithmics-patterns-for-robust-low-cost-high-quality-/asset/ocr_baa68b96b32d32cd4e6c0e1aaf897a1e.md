Hinton, and McClelland (1986). This MLP connects an input layer to a hidden layer, and the hidden layer to the output layer, and comprises a three-layer network. The architecture of the MLP is far simpler than that of the NNs described above in the following ways:

+   1. The ANN has a specific input and output layer. For an ANN, these would be functionally replaced by sensory (input) and motor (output) neurons, furthering the complexity of the NNN from that described above.

+   2. The ANN has only a single hidden layer that connects the input and output layers. The NNN, on the other hand, consists of three (cerebellum) or six (cerebral cortex) layers, or a much less structured, more highly interconnected architecture.

+   3. The number of connections in the MLP is very small. Typically, each input node, IN, connects to each hidden layer node, HLN, and each HLN in turn to each output node, ON. If the number of nodes in each of these three layers are \(N_{IN}\), \(N_{HLN}\), and \(N_{ON}\), respectively, then the total number of connections, \(N_C\), is

```
\(N_C = N_{HLN}(N_{IN} + N_{ON}),\)
```

for which the mean number of connections per node, \(\mu_{C/N}\) is

```
\(\mu_{C/N} = \frac{N_{HLN}(N_{IN} + N_{ON})}{N_{IN} + N_{ON} + N_{HLN}}.\)
```

If the number of nodes at each of the three layers are equal, then

```
\(\mu_{C/N} = 0.67 N_{HLN}.\)
```

If, however, \(N_{IN}\) and \(N_{ON}\) are >> \(N_{HLN}\), as may be the case for imaging applications, then

```
\(\mu_{C/N} \approx N_{HLN}.\)
```

In other words, \(\mu_{C/N}\) is \(O(N)\). Unless the number of hidden nodes is abnormally large—the range of hidden nodes typically used is from roughly 20 to 100—this is approximately two orders of magnitude less than the mean number of connections per node in the human brain. As a better direct comparison, though, we should compare the ANN to a ganglion, that is, a peripheral nerve center. For this NNN, the mean number of connections per node—1 should say per neuron here—is intermediate to that of the MLP and the human brain regions described above.

Regardless, we must keep in mind that the relationship between the mean number of connections and the complexity of a neural network—not to mention its capacity for learning—is nonlinear. Assuming that all synapses are independent and contribute relatively equally to learning and neural processing, the relationship between \(\mu_{C/N}\) and ANN or NNN complexity is geometric.

+   4. The number of synapses is not equal to the number of connections in a living neural network, as it is in the ANN MLP. In an ANN, new synapses are grown during learning (Bailey and Kandel, 2008), allowing the same neuron not only to connect to new postsynaptic neurons but also to add new connections to existing postsynaptic connections.