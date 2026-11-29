However, the constant zero gradients for negative input values will prevent the update of relevant parameters during the gradient descent. Consequently, various neurons lose their sensitivity to input changes and vanish, a phenomenon known as the dying ReLU problem. In contrast, the output activations are unconstrained for positive values, resulting in exploding activations. Two variants of the ReLU function were proposed to address the abovementioned limitations. First, the Leaky ReLU introduces a constant slight negative slope for the non-positive region, allowing a small non-zero gradient, which overcomes the dying ReLU problem. This is realized by scaling negative activations via a constant scalar value α << 0 as follows

LeakyReLU(x) = max(0,x) + α min(0,x). (2.11)

Second, to allow for variable negative slope values, the Parametric Rectified Linear Unit (PReLU) extends the LeakyReLU by leveraging a learnable α instead.

**Sigmoid.** The sigmoid function, or a squashing function, transforms a real-valued input to a range of (0,1).

sigmoid(x) = 1 / (1 + exp(-x)). (2.12)

It is typically utilized for binary classification problems to map the output logits into probabilities. Due to the bell-shaped derivative function, the gradients moving toward the tail for large values in either direction hit a plateau, causing the gradients to vanish, posing a challenge to the optimizer.

**Hyperbolic Tangent (tanh).** A shifted version of the sigmoid function, namely the tanh function transforms the input into a range of (-1,1).

tanh(x) = (1 - exp(-2x)) / (1 + exp(-2x)). (2.13)

Compared to the sigmoid function, tanh yields higher gradients, providing a larger learning signal thus more significant parameters update. Moreover, the tanh function is symmetric around zero and hence faster convergence.