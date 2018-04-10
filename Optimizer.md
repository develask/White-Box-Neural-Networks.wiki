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
    * <p align="justify"> <code>train_step</code>: This method defines how to update the parameters of the NN for one given mini-batch. Typically, there will be three important calls inside this function. First, it will compute the gradients of the parameters of the network with <code>NN.compute_minibatch_grad</code>. Then, based on those gradients, the next update will be computed calling <code>NN.apply_to_gradients</code>. Finally, the parameters will be updated with <code>NN.update_model</code>.  </p>
    * <p align="justify"> <code>fit</code>: This method organizes the logic of the calls to <code>train_step</code>. In the SGD the training procedure is divided in epochs with different learning rates. Then, for each epoch, the training set is divided in random mini-batches of size  <code>batch_size</code> and a training step is computed with each of them. Additionally, the  <code>fit</code> method allows running an arbitrary function at the end of each epoch, which is generally used for printing the training/validation loss or other metrics. </p>


