<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>


<p align="justify"> In this section we show how the described methods from each class work with each other when i) defining and initializing a neural network, ii) training it with some data, and iii) propagating new inputs to get the output of the net. </p>

## Defining and initializing a neural network

<p align="justify"> When defining a new NN, three classes are involved: the NN class, the Layer class, and the Initializer class. First, the user needs to define (instantiate) all the layers that will compose the NN sequentially <b>[añadir link a ejemplo en el futuro]</b>. Then each layer also instantiates as many Initializer objects as it needs to initialize its parameters. </p>

<p align="justify"> After that the user needs to describe the structure or hierarchy between layers with the <code>addNext</code> and/or the <code>addNext</code> commands <b>[añadir link a ejemplo en el futuro]</b>. Each of the calls to this commands also tells the layers which are their previous ones.</p>

<p align="justify"> Once the layers are defined and their connections declared, we can build an NN object. After instantiating it we need to tell it which are the input layers to the net with the <code>add_inputs</code> command. </p>

<p align="justify"> Finally, we can <code>initialize</code> the NN. Doing that the NN object computes which is a correct propagation order of the layers, and then the parameters of each layer are initialized. Note that this cannot be done earlier since at the time the layers are declared the shape of the parameter tensors are not always known.</p>

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/ds_1.svg?sanitize=true"/>
  <br/>
  <br/>
</div>

## Training a neural network

<p align="justify"> If we want to modify the parameters of an NN we have already initialized to fit some training data, we first need to instantiate an Optimizer. In this instantiation we need to tell the Optimizer which NN object it will work on top of. </p>

<p align="justify"> Then we "only" need to run the <code>fit</code> command to train the net, where we also specify the hyperparameters of the optimization procedure. This will start a process that can take quite a lot of time. Without a big loss of generality, I in the diagram the flow of the SGD is shown.</p>

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/ds_2.svg?sanitize=true"/>
  <br/>
  <br/>
</div>


<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/ds_3.svg?sanitize=true"/>
  <br/>
  <br/>
</div>


<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/ds_4.svg?sanitize=true"/>
  <br/>
  <br/>
</div>

