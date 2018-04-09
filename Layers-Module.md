<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>

<p align="justify"> In WBNN, a (non-input) layer is a Python object that allows to compute a multivariable, differentiable, and potentially parametrical mathematical function. Every layer in WBNN needs to have a number of attributes and methods implemented. The most important attributes are these: </p>

* **Attributes**
  * `name`: The name of the layer.
  * `next`: The list of next layers in the propagation step.
  * `prev`: The list of previous layers in the propagation step.
  * `next_recurrent`: The list of recurrent layers that take as input the output of the layer in the next time step.
  * `prev_recurrent`: The list of layers from which the layer takes the output in the previous time step as input.
  * `a`: The list of outputs of the layer throughout all the time steps.
  * `error`: The list of gradients of the loss in respect to the layer's output throughout all the time steps.
  * `initializer`: An object that determines how the parameters of the net are initialized.
  * _layer specific parameters_: If the function that the layer computes is parametric, then these parameters will also need to be defined here.

As it happens with the NN class, in Layer there are methods related to i) the initialization, ii) the propagation, iii) the back-propagation, and iv) save/load.

* **Methods**
   1. **Initialization**
    * <p align="justify"> <code>setInitializer</code>: Sets the selected initializer for the parameters of the layer.</p>
    * <p align="justify"> <code>initialize</code>: Initializes the parameters according to the <code>initializer</code>.</p>
    * <p align="justify"> <code>addNext</code>, <code>addNextRecurrent</code>, <code>__addPrev__</code>, <code>__addPrevRecurrent__</code>: These functions fill the <code>next</code>, <code>next_recurrent</code>, <code>prev</code>, and <code>prev_recurrent</code> during the initialization of the neural network. Note than even though the Layer object needs to know which are the (recurrent) next and previous layers, during the definition of the network only the next layers need to be specified. Then the previous layers are internally defined according to the net structure.</p></b>

   2. **Propagation**
    * <p align="justify"> <code>get_Output_dim</code>: Returns the dimension (a scalar) of the output vector of the layer.</p>
    * <p align="justify"> <code>prop</code>: Computes and returns the output of the layer. The input is taken from the previous layers in <code>prev</code> and <code>prev_recurrent</code>.</p>
    * <p align="justify"> <code>get_Output</code>: Returns the output of the layer once it has been computed.</p>

   2. **Propagation**



