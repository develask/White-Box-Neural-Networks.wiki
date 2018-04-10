<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>

<p align="justify">The aim of this class is to bring the functions and methods to build a Neural Network. The network is composed of different layers, and the hierarchy (structure) is set by hand when defining the network.</p>

<p align="justify">The NN class has four attributes that define the structure of the neural network.</p>

* **Attributes**
  * `name`: The name of the net.
  * `inputs`: The input layers.
  * `output_layers`: The output layers.
  * `prop_order`: A list of all the layers in the network, in the order to correctly propagate the inputs.

<p align="justify">On the other hand, the NN class includes 15 methods to i) initialize the network, ii) propagate the inputs, iii) compute the gradients and train the network, and iv) save and load the model. </p>

* **Methods**
   1. **Initialization**
    * <p align="justify"> <code> add_inputs</code>: This method is explicitly called by the user after she/he has defined the layers of the network and the hierarchy. The purpose of the method is to set which of the layers act like input layers.</p>
    * <p align="justify"> <code>calculate_layer_order</code>: This method calculates a correct propagation order of the layers and sets the <code>prop_order</code> attribute accordingly.
    * <p align="justify"> <code>initialize</code>: This is the last method that needs to be explicitly called by the user, just after calling <code>add_inputs</code>. <code>initialize</code> will call <code>calculate_layer_order</code> to set the <code>prop_order</code> attribute, it will also set <code>output_layers</code>, and initialize each layer in the network.</p><br/>
  2. **Propagation**
  * <p align="justify"> <code>prop</code>: Given an input, this method propagates it across all the layers and returns the outputs of all the output layers and at all the time steps, if the net were recurrent.</p>
  * <p align="justify"> <code>get_Output</code>: Returns the outputs of all the output layers and at all the time steps, but does no computation. Thus it requires a previous call to `prop`.</p><br/>
  3. **Gradient computing and training**
  * <p align="justify"> <code>backprop</code>: Given a batch of inputs and desired outputs, this method computes the partial derivatives of the loss with respect to the parameters of the layers of the NN. The gradients are kept not in the NN class but in each layer.</p>
  * <p align="justify"> <code>reset_gradients</code>: Resets the gradients of all the layers of the network.</p>
  * <p align="justify"> <code>apply_to_gradients</code>: An auxiliary method that allows applying a function to all the gradients.</p>
  * <p align="justify"> <code>get_gradients</code>: Returns the gradients once these have been computed.</p>
  * <p align="justify"> <code>set_gradients</code>: Sets the gradients.</p>
  * <p align="justify"> <code>compute_minibatch_grad</code>: Given a minibatch of training examples, this method computes the gradients, scales them by the batch size and returns the scaled gradients and the loss of the batch. The latter is not normalized by the batch size.</p>
  * <p align="justify"> <code>update_model</code>: Updates the parameters of all the layer according to the current gradients. Note that generally these will not be the real gradients. Externally the optimizers will change them during the optimization process (e.g. an SGD optimizer will scale the gradients by a learning rate).</p>
  * <p align="justify"> <code>get_loss_of_data</code>: Propagates a batch of inputs an returns the average loss. This function is not used anywhere else, it is written mainly for testing purposes or to compute the eval loss during the training process.</p><br/>
  4. **Saving and loading**
  * <p align="justify"> <code>save</code>: Saves the NN instance in the specified directory.</p>
  * <p align="justify"> <code>load</code>: Loads a NN instance from the specified directory.</p>


