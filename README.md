# zero-to-hero

My learning log for Andrej Karpathy's [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html). The lecture code
is Karpathy's, typed out by hand as I follow the videos; it is not original work.

## Progress
Each lecture is split into checkpoints (A1, A2, and so on), and each checkpoint ends in a commit. A folder's README says what
its checkpoints cover.

| Lecture | Topic | Folder | Status |
|---|---|---|---|
| 1 | [The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) | [a_micrograd](a_micrograd) | A1 to A3 typed along; tidy-up next |
| 2 | [The spelled-out intro to language modeling: building makemore](https://www.youtube.com/watch?v=PaCmpygFfXo) | `b_makemore` | not started |
| 3 | [Building makemore Part 2: MLP](https://youtu.be/TCH_1BHY58I) | `b_makemore` | not started |
| 4 | [Building makemore Part 3: Activations & Gradients, BatchNorm](https://youtu.be/P6sfmUTpUmc) | `b_makemore` | not started |
| 5 | [Building makemore Part 4: Becoming a Backprop Ninja](https://youtu.be/q8SA3rM6ckI) | `b_makemore` | not started |
| 6 | [Building makemore Part 5: Building WaveNet](https://youtu.be/t3YJ5hKiMQ0) | `b_makemore` | not started |
| 7 | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) | `c_gpt` | not started |
| 8 | [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) | `d_tokenizer` | not started |

## Beyond the lectures
| Folder | What it will hold | Status |
|---|---|---|
| `a_micrograd/plus/` | the parts of [karpathy/micrograd](https://github.com/karpathy/micrograd) that the lecture leaves out (relu, a Module base class, a linear last layer, tests against PyTorch, and the two-moons demo), re-implemented, plus a numerical gradient check | planned |
| `t_torch/` | PyTorch practice beside the lectures: tensors, autograd, `nn.Module`, data loading, and debugging | planned |

## How to run
Needs [uv](https://docs.astral.sh/uv/), which also installs Python 3.12 if it is missing, and the Graphviz program `dot` for
the graph drawings in lecture 1 (on Ubuntu: `sudo apt install graphviz`).

```bash
git clone https://github.com/ShubhankarG711/zero-to-hero.git
cd zero-to-hero
uv sync
uv run jupyter lab
```

In JupyterLab, open a notebook (for example `a_micrograd/micrograd.ipynb`) and choose Kernel, Restart Kernel and Run All
Cells. On Linux, the PyTorch package from PyPI brings NVIDIA's CUDA libraries with it, so the first `uv sync` downloads
several gigabytes. Lecture 1 runs on a CPU.

## Layout
```
zero-to-hero/
  README.md          this page
  pyproject.toml     the project: Python version and packages (written by uv)
  uv.lock            the exact version of every package (written by uv)
  .python-version    3.12
  a_micrograd/       lecture 1 (its README says what is inside)
  src/zero_to_hero/  the starter package that uv init made; the notebooks do not use it
```
Folders for later lectures appear when I start them.

## About this log
All code here is typed by me. The README files are written with help from Claude, and I read and correct every line. A commit
whose message says `(SEEN fix)`, or a line that ends in `# SEEN`, holds code I took from a worked answer rather than worked out
myself.

## Credits
- Andrej Karpathy's lectures, [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html), and their notebooks,
  [karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) (MIT License, Copyright (c) 2022 Andrej Karpathy).
- [karpathy/micrograd](https://github.com/karpathy/micrograd), the engine and the small neural-network library that lecture 1
  builds (MIT License, Copyright (c) 2020 Andrej Karpathy).

<details><summary>MIT License text (the same for both repositories)</summary>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software
is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR
IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
</details>
