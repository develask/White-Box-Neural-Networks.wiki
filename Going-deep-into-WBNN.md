<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>

The hierarchy of the modules in WBNN is very simple. There are three main modules:

* [**Layers**](https://github.com/develask/White-Box-Neural-Networks/wiki/Layers)

  <p align="justify">In WBNN, Neural Networks are composed of layers. The transformation that each layer computes is defined here, and also its parameters.</p>

* [**NN class**](https://github.com/develask/White-Box-Neural-Networks/wiki/NN)

  <p align="justify">The NN class is responsible for generating the internal structure of the Neural Network. This structure is defined by the set of layers that compose the Neural Network, and by their connections.</p>

* [**Optimizers**](https://github.com/develask/White-Box-Neural-Networks/wiki/Optimizer)

  <p align="justify">Given some training data, the parameters of the layers can be learned according to the optimization techniques implemented in this module.</p>

<p align="justify">Additionally, there is a less important module which controls the <a href="https://github.com/develask/White-Box-Neural-Networks/wiki/Parameter-Initializer"><b>initialization of the parameters</b></a> of each layer in the net.</p>

<p align="center"><img src="https://github.com/develask/White-Box-Neural-Networks/wiki/wbnn_hierarchy.png" /></p>
