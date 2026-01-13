# Awesome Neuroscience RNNs

A curated list of resources at the fascinating intersection of **Recurrent Neural Networks (RNNs)** and **Neuroscience**.
This list focuses on RNNs not just as engineering tools, but as models for biological computation, dynamical systems, and cognitive processes.

This list is currently maintained by I. Memming Park. 

## Datasets and Benchmarks

### Neuroscience/Psychology Task Suites
*   **[NeuroGym](https://github.com/neurogym/neurogym)**
    *   A collection of standard neuroscience tasks (Perceptual Decision Making, Context-Dependent Integration, etc.) wrapped in the OpenAI Gym interface.
    *   *Why use it:* Don't reinvent the wheel; test your models on standard benchmarks.
*   **[PsychRNN](https://github.com/murraylab/PsychRNN)**
    *   TensorFlow-based framework specifically designed for training RNNs on cognitive tasks.
### Dynamical Systems
*   **[dysts](https://github.com/williamgilpin/dysts)**
    *   A benchmarking dataset of 100+ chaotic dynamical systems. Excellent for testing time-series prediction capabilities.

## Training

### Specialized Optimizers
*   **[SOFO](https://github.com/hennequin-lab/SOFO)**
    *   **Stochastic Optimization for Forward-Only**. A memory-efficient, second-order approximate optimizer. Great for online learning and biological plausibility.
    *   *Implementations:* JAX, PyTorch (not as fast as JAX), OCaml.


### Reservoir Computing
*   **[ReservoirPy](https://github.com/reservoirpy/reservoirpy)**
    *   Efficient and flexible reservoir computing tools in Python.
*   **[PyRCN](https://github.com/PlasmaControl/PyRCN)**
    *   A lightweight library for Reservoir Computing Networks.

## Lectures & Tutorials

### Neuroscience Perspective
*   **MIT CBMM** Robert Guangyu Yang's tutorial: [Recurrent neural networks for cognitive neuroscience](https://www.youtube.com/watch?v=k5bQnPtX3wY)
*   **COSYNE 2021 Tutorial: Recurrent Neural Networks**
    *   **Kanaka Rajan**: [Part 1: Foundations](https://www.youtube.com/watch?v=s3b-g1_Y_1k), [Part 2: Applications](https://www.youtube.com/watch?v=s3b-J2g9F0Q), [Course Resources](https://www.rajanlab.com/resources)
*   **Neuromatch Academy (Computational Neuroscience)**
    *   [Nicolas Brunel (2020)](https://www.youtube.com/watch?v=pheMShOHoIk)
    *   **Julijana Gjorgjieva (2020)**: [Tutorial 1](https://www.youtube.com/watch?v=p848349hPyw), [Tutorial 2](https://www.youtube.com/watch?v=Ox3ELd1UFyo)
*   [Jonathan Kao (Caltech, 2022)](https://www.youtube.com/watch?v=8SExjR1ixas)

### Machine Learning Perspectives
*   **MIT 6.S191**: [Ava Amini on Recurrent Neural Networks (2025)](https://www.youtube.com/watch?v=GvezxUdLrEk)
*   [Stanford CS231n 2017](https://www.youtube.com/watch?v=6niqTuYFZLQ)
*   **Yoshua Bengio**:
    *   [Deep Learning Summer School (2016)](https://videolectures.net/videos/deeplearning2016_bengio_neural_networks)
    *   [Deep Learning for RL Summer School (2019)](https://www.youtube.com/watch?v=OgGbCGneuik)
*   **Andrej Karpathy**:
    *   [The Unreasonable Effectiveness of RNNs (Blog)](http://karpathy.github.io/2015/05/21/rnn-effectiveness/)
    *   [Lecture on RNNs (2016)](https://www.youtube.com/watch?v=yCC09vCHzF8)
*   **Alex Graves**: [Lecture at Oxford (2015)](https://www.youtube.com/watch?v=-yX1SYeDHbg)
*   [Lex Fridman (MIT, 2017)](https://www.youtube.com/watch?v=nFTQ7kHQWtc)
*   **CMU RNN Lectures**:
    *   [Bhiksha Raj (2019)](https://www.youtube.com/watch?v=YYNNTrSROa4)
    *   [Basics Recitation](https://www.youtube.com/watch?v=QA-2fgrcWb8)

---
## License

This document (`awesome_neuro_RNN.md`) is released into the public domain under [CC0 1.0 Universal (CC0 1.0) Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/).
Feel free to contribute by sending a pull request.
