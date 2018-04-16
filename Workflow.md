<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>


<p align="justify"> In this section we show how the described methods from each class work with each other when i) defining and initializing a Neural Network, ii) training it with some data, and iii) propagating new inputs to get the output of the net. </p>

## Defining and initializing a Neural Network

<p align="justify"> When defining a new NN, three classes are involved: the NN class, the Layer class, and the Initializer class. First, the user needs to define (instantiate) all the layers that will compose the NN sequentially <b>[añadir link a ejemplo en el futuro]</b>. Then each layer also instantiates as many Initializer objects as it needs to initialize its parameters. </p>

<p align="justify"> After that the user needs to describe the structure or hierarchy between layers with the <code>addNext</code> and/or the <code>addNext</code> commands <b>[añadir link a ejemplo en el futuro]</b>. Each of the calls to this commands also tells the layers which are their previous ones.</p>

<p align="justify"> Once the layers are defined and their connections declared, we can build an NN object. After instantiating it we need to tell it which are the input layers to the net with the <code>add_inputs</code> command. </p>

<p align="justify"> Finally, we can <code>initialize</code> the NN. Doing that the NN object computes which is a correct propagation order of the layers, and then the parameters of each layer are initialized. Note that this cannot be done earlier since at the time the layers are declared the shape of the parameter tensors are not always known.</p>

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/ds_1.svg?sanitize=true"/>
  <br/>
  <br/>
</div>

## Training a Neural Network

<p align="justify"> If we want to modify the parameters of an NN we have already initialized to fit some training data, we first need to instantiate an Optimizer. In this instantiation we need to tell the Optimizer which NN object it will work on top of. </p>

<p align="justify"> Then we "only" need to run the <code>fit</code> command to train the net, where we also specify the hyperparameters of the optimization procedure. This will start a process that can take quite a lot of time. Without a big loss of generality, in the diagram below the flow of the SGD is shown.</p>

<p align="justify"> The SGD is an iterative method where each iteration is usually called an epoch. At the beginning of each epoch, the training data is divided into random mini-batches. Then the Optimizer calls the <code>compute_minibatch_grad</code> method of the NN with each mini-batch.</p>

<p align="justify"> Inside the NN, the first thing it is done is to reset to zero all the gradients in every layer with <code>reset_grads</code>. Then everything is ready to call the <code>backprop</code> method, the most important one. </p>

<p align="justify"> After another reset, the backpropagation starts with propagating all the mini-batch inputs at once, and saving the outputs of every layer in each time step (there will only be one time step in the case that the network is not recurrent). The second step of the backpropagation algorithm involves backpropagating the error (the derivative of the loss function) from the last layer to the first one and from the last time step to the first one. For that a double <i>for</i> loop is done. Additionally, we need another loop to iterate over all the next layers of a given layer and to ask them their contribution in the layer's error with <code>get_error_contribution</code>. Finally, once all the errors have been computed, each layer is asked to compute the gradients of the loss function with respect to its parameters, with the <code>compute_gradients</code> function. Before returning these gradients to the optimizer, the NN normalizes them by the mini-batch size.</p>

<p align="justify"> Then the optimizer needs to compute the new parameters given the gradients. In the case of the SGD, it will only decrement them by a small amount, and that amount is the gradients divided by the learning rate (<i>lr</i> in the figure). To do that, the gradients are first scaled with <code>apply_to_gradients</code>. Finally the model is updated with <code>update_model</code>, which subtracts the (previously scaled) gradients to the parameters.</p>

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/ds_2.svg?sanitize=true"/>
  <br/>
  <br/>
</div>

## Propagating inputs in a trained Neural Network

<p align="justify"> Once we have a trained NN, there are usually two things we might want to do: compute the output of the net given some inputs and compute the loss of some input/desired output pairs. Both are very similar and can be done easily, with just a command. </p>

<p align="justify"> If we only want the outputs of the net given some inputs, we can call the <code>prop</code> function of the NN, which will call the <code>prop</code> of each layer in the net after resetting them. Note that if we wanted to get not only the final output of the net but also the output of some hidden layers, we can call the <code>get_Ouput</code> method of those layers after the propagation. </p>

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/ds_4.svg?sanitize=true"/>
  <br/>
  <br/>
</div>

<p align="justify"> If we only want the outputs of the net given some inputs, we can call the <code>prop</code> function of the NN, which will call the <code>prop</code> of each layer in the net after resetting them. Note that if we wanted to get not only the final output of the net but also the output of some hidden layers, we can call the <code>get_Ouput</code> method of those layers after the propagation. </p>

<p align="justify"> If what we want is to compute the loss of a batch of input/desired output pairs, we should use the <code>get_loss_of_data</code> method of the NN. This will basically call the aforementioned <code>prop</code> method, but in this case with the desired outputs as an additional argument. This lets the function know that we have to compute also the loss function. </p>


<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/ds_3.svg?sanitize=true"/>
  <br/>
  <br/>
</div>



