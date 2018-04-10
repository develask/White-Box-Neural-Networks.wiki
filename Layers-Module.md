<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>

<p align="justify"> In WBNN, a (non-input) layer is a Python object that allows computing a multivariable, differentiable, and potentially parametrical mathematical function. Every layer in WBNN needs to have a number of attributes and methods implemented. The most important attributes are these: </p>

* **Attributes**
  * `name`: The name of the layer.
  * `next`: The list of next layers in the propagation step.
  * `prev`: The list of previous layers in the propagation step.
  * `next_recurrent`: The list of recurrent layers that take as input the output of the layer in the next time step.
  * `prev_recurrent`: The list of layers from which the layer takes the output in the previous time step as input.
  * `a`: The list of outputs of the layer throughout all the time steps.
  * `error`: The list of gradients of the loss with respect to the layer's output throughout all the time steps.
  * `initializer`: An object that determines how the parameters of the net are initialized.
  * _layer specific parameters_: If the function that the layer computes is parametric, then these parameters will also need to be defined here.

As it happens with the NN class, in Layer there are methods related to i) the initialization, ii) the propagation, iii) the back-propagation, and iv) save/load.

* **Methods**
   1. **Initialization**
    * <p align="justify"> <code>setInitializer</code>: Sets the selected initializer for the parameters of the layer.</p>
    * <p align="justify"> <code>initialize</code>: Initializes the parameters according to the <code>initializer</code>.</p>
    * <p align="justify"> <code>addNext</code>, <code>addNextRecurrent</code>, <code>__addPrev__</code>, <code>__addPrevRecurrent__</code>: These functions fill the <code>next</code>, <code>next_recurrent</code>, <code>prev</code>, and <code>prev_recurrent</code> during the initialization of the neural network. Note than even though the Layer object needs to know which are the (recurrent) next and previous layers, during the definition of the network only the next layers need to be specified. Then the previous layers are internally defined according to the net structure.</p><br/>
   2. **Propagation**
    * <p align="justify"> <code>get_Output_dim</code>: Returns the dimension (a scalar) of the output vector of the layer.</p>
    * <p align="justify"> <code>prop</code>: Computes and returns the output of the layer. The input is taken from the previous layers in <code>prev</code> and <code>prev_recurrent</code>.</p>
    * <p align="justify"> <code>get_Output</code>: Returns the output of the layer once it has been computed.</p><br/>

   3. **Back-Propagation**
    * <p align="justify"> <code>backprop_error</code>: Computes the gradient of the loss with respect to the output of the layer. For that it iterates over all the next (recurrent) layers and sums the error contribution of each, as it rules the chain rule. </p>
    * <p align="justify"> <code>get_error_contribution</code>: Given a previous layer, this method computes the error contribution of this layer to the previous one. </p>
    * <p align="justify"> <code>compute_gradients</code>: Once the gradient with respect to the output of the layer is computed, the gradient with respect to the parameters can also be calculated via this function. Since each layer depends on different parameters, this funciton is also heavily layer-dependent. </p>
    * <p align="justify"> <code>reset_grads</code>: Resets to zero the gradient with respect to the parameters of the layer. This function is called at the beginning of each minibatch in the training procedure.</p>
    * <p align="justify"> <code>reset</code>: Resets to zero the gradient with respect to the parameters of the layer and also the output of the layer.</p>
    * <p align="justify"> <code>apply_to_gradients</code>: Applies a function to the gradient with respect to the parameters of the layer.</p>
    * <p align="justify"> <code>update</code>: Updates the parameters of the layer according to the current gradients.</p><br/>

   4. **Save and load**
  * <p align="justify"> <code>save</code>: Saves the layer instance in the specified directory.</p>
  * <p align="justify"> <code>load</code>: Loads a layer instance from the specified directory.</p>




