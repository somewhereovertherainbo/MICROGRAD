# micrograd, rebuilt

My walk-through of Andrej Karpathy's micrograd: a scalar Value class with reverse-mode automatic differentiation, a computation graph drawn with graphviz, and a small MLP (Neuron, Layer, MLP) trained by gradient descent.

On a four-example toy dataset with targets 1, −1, −1, 1, the loss falls from 5.73 to under 0.1 and the predictions end close to their targets (0.98, −0.99, −0.97, 0.97).

Based on [karpathy/micrograd](https://github.com/karpathy/micrograd).
