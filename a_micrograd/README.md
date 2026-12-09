# Lecture 1: micrograd

My notebook for lecture 1 of Neural Networks: Zero to Hero,
[The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0).
It builds a tiny automatic-differentiation engine: a `Value` class that records how each number was computed and then sends
gradients back through that record (backpropagation). A small neural network is then trained on top of it.

## What it covers
- **A1, Value with + and *, graph drawn:** the derivative as a slope, measured with a small step h; the `Value` class with
  addition and multiplication; the expression graph of L = (a*b + c)*f, drawn with Graphviz.
- **A2, backward and tanh:** gradients through a tanh neuron by hand with the chain rule; a `_backward` function for each
  operation; a topological sort and `backward()`; a value used twice, which is why each `_backward` adds with `+=`; more
  operations (exp, power, division, and subtraction); the neuron again with tanh built from exp and arithmetic; the same
  neuron's gradients computed with PyTorch's autograd for comparison.
- **A3, a tiny MLP trained:** `Neuron`, `Layer`, and `MLP` classes; a network with 3 inputs, two hidden layers of 4 neurons,
  and 1 output; a squared-error loss on four samples; gradient descent, with the gradients reset to zero before each backward
  pass.

Also in the notebook: `__rsub__` and `__rtruediv__`, two operators from Karpathy's micrograd repository that the lecture does
not type.

## Files
- `micrograd.ipynb`: the notebook.

## How it was made
Typed along with the lecture. The `Value` engine and the `Neuron`, `Layer`, and `MLP` classes follow
[karpathy/micrograd](https://github.com/karpathy/micrograd).

## Run
From the repository root, after `uv sync` (see the front page):

```bash
uv run jupyter lab
```

Open `a_micrograd/micrograd.ipynb`, then choose Kernel, Restart Kernel and Run All Cells. The graph drawings need the
Graphviz program `dot` (on Ubuntu: `sudo apt install graphviz`).

## Credits
Andrej Karpathy's lecture and its notebooks, [karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) (MIT
License, Copyright (c) 2022 Andrej Karpathy), and [karpathy/micrograd](https://github.com/karpathy/micrograd) (MIT License,
Copyright (c) 2020 Andrej Karpathy). The license text is on the front page.

## Next
A tidy-up pass on this notebook.
