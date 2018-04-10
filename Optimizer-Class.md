<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>

<p align="justify">The optimizer class works on top of an instance of the NN class and trains it according to some training data. Basically, an optimizer will divide the training data into batches, compute the derivatives of the selected loss with respect to the parameters of the net, and update them according to a heuristic criteria.</p>

<p align="justify">Currently only the most common Stochastic Gradient Descent optimizer with exponentially decreasing learning rate and gradient clipping is implemented, but implementing new optimizers is straightforward. In the case of this SGD, the attributes of the optimizer are these:</p>

* **Attributes**
  * `batch_size`: The mini-batch size.
  * `nb_epochs`: The number of epochs the NN will be trained.
  * `lr_start`: The starting learning rate.
  * `lr_end`: The final learning rate.
  * `clipping`: The maximum absolute value the gradients can take. If they exceed this value they will be clipped to it.

Then only two methods are specified: `train_step` and `fit`.

* **Methods**
    * <p align="justify"> <code>train_step</code>: Sets the selected initializer for the parameters of the layer.</p>


