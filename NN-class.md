<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>

<p align="justify">The aim of this class is to bring the functions and methods to build a Neural Network. The network is made of different layers, and during the initialization process, a propagation order will be defined.</p>

<p align="justify">In order to provide all the functionalities, involving the method to propagate and backpropagate the network, next attributes and methods have been developed:</p>

* **Attributes**

  * `name`: An attribute to name the net.
  * `inputs`: This attribute contains the input layers.
  * `output_layers`: This attribute contains the output layers.
  * `prop_order`: Through this attribute, the layers propagation other is defined in order to ease other functions the interaction between layer.

* **Methods**
  * `add_inputs`: Once each layer has their relationships between their previus and following layers, this methos is used to tell the net which are the input layers of the net and set it on `inputs` attribute. This method allow as input a Layer object or an iterable of Layers.
  * `calculate_layer_order`: Using `inputs` attribute, this method is able to calculate the propagation order and set it to `prop_order` attribute.
  * `initialize`: After adding all inputs, this method is called with intention to calculate the propagation order (using `calculate_layer_order()`), initialize each layer and put in `output_layers` the layers without next layers.
  * `prop`: Given an input, it propagates around all layers and returns all outputs.
  * `get_Output`: A function that returns all outputs after propagating some inputs.
  * `backprop`:
  * `reset_gradients`:
  * `apply_to_gradients`:
  * `get_gradients`:
  * `set_gradients`:
  * `compute_minibatch_grad`:
  * `update_model`:
  * `get_loss_of_data`:
  * `save`:
  * `load`:


