# **QSR Visualizer**

The expressive power (and consequently the computational complexity) of the combined spatio-temporal formalisms obviously depends on three parameters:

1. _the expressivity of the spatial component_
2. _the expressivity of the temporal component, and_
3. _the interaction between the two components allowed in the combined logic_

[David Gabelaia et. al. 2005](https://www.aaai.org/Papers/JAIR/Vol23/JAIR-2305.pdf)

The paper states, if there exists a topological model, M, then it should have been formed by the algebra described by RCC (Region Connection Calculus). [QSR library](https://qsrlib.readthedocs.io/en/latest/) is a unique tool that can compute the Allen's Interval Algebra (AIA) temporal logics. 

In statistics, given the model, we are able to predict the data within a given universal set. To assist the OpenVINO's Intermediate Representation (IR) Model, bespoke statistical models define the spatio-temporal formalisms required for various use cases. An example of the use case transforming one digit to another digit using a Gaussian noise vector of size `100` units with [Simple GAN](https://github.com/aswinvk28/simple-gan) has been provided below:

![1](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-1-3.gif) ![2](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-4-8.gif) ![3](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-5-9.gif) ![4](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-8-5.gif) ![5](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-9-3.gif)

All of the noise vectors supplied to the [GeneratorNet.py](https://github.com/aswinvk28/simple-gan/blob/master/network/GeneratorNet.py) are learned for best output. Once an optimized IR model is developed, the sample Temporal Difference Custom Layer intercepts the successful inputs to create the simulation as demonstrated.

***

### **IR Model as a Functional Component**

![Model](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/3.model.png)

An input node exposed to the frozen IR model is learned by the Custom Layer which forms part of another System

***

### **IR Model as an Entity**

![Model](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/4.model.png)  

Both input and output nodes exposed provide feedback to an Adjacent System

# Literature Survey on Qualitative Spatial Relations (QSR) and Distance Vectors

When two model state spaces interact, their interiors are essential candidates for analysis.

When two model state spaces are statistically valued, as given in:

- [State Space: Speech (README.md)](https://github.com/Speech-VINO/qsr-visualizer/tree/master/speech/state_space/README.md)

- [State Space: OCR (README.md)](https://github.com/Speech-VINO/qsr-visualizer/tree/master/ocr-data/state_space/README.md)

their binder models such as Factor Analysis (FA) and Singular Value Decomposition (SVD) respectively, behave as a search tree. Such a search tree can be formulated as stated in [David Gabelaia et. al. 2005] and it is essential to create our concept `IR Model as an Entity`.

In propositional temporal logics (PTL), Boolean combinations of RCC-8 are used as temporal operators. If we take an Overlap of two distinct world trace objects, they can be represented by:

- (W1) intersection (W2')