<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>

## Downloading and installing WBNN

<p align="justify">To download this tookit first clone the GitHub project. This can be done via the online interface or running the command below in the folder you want to keep the code:</p>

```bash
cd /path/to/folder/of/WBNN
git clone git@github.com:develask/White-Box-Neural-Networks.git
```

Then you might want to export its path, adding this line to the `~/.bashrc` file:

```bash
EXPORT PYTHONPATH=$PYTHONPATH:"/path/to/folder/of/WBNN/wbnn"
```

## Creating a simple Neural Network
First of all, WBNN needs to be imported in the Python script:

```python
import wbnn
```

### Define a network structure

<p align="justify">Then, if we want to train a new NN, we need to define its architecture: the layers and the connections between them. For example, if we were about to train <b>the Multilayer Feedforward NN with with multiple inputs</b> shown below:</p>

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/Getting_started.png"/>
  <br/>
  <br/>
</div>

```python
# Define layers
x1 = wbnn.layers.Input(input1_size, "x1 name")
x2 = wbnn.layers.Input(input2_size, "x2 name")
x3 = wbnn.layers.Input(input3_size, "x3 name")

fc1 = wbnn.layers.Fully_Connected(hidden_size_1, "fc1 name")
ac1 = wbnn.layers.Activation("relu", "ac1 name")

fc2 = wbnn.layers.Fully_Connected(hidden_size_2, "fc2 name")
ac2 = wbnn.layers.Activation("tanh", "ac2 name")

fc3 = wbnn.layers.Fully_Connected(hidden_size_3, "fc3 name")
ac3 = wbnn.layers.Activation("sigmoid", "ac3 name")

logits = wbnn.layers.Fully_Connected(output_dim, "logits name")
sm = wbnn.layers.Activation("softmax", "sm name")

loss1 = wbnn.layers.Loss("ce1", "loss 1")
loss2 = wbnn.layers.Loss("ce1", "loss 2")

# Define connections between the layers
x1.addNext(fc1)
fc1.addNext(ac1)

ac1.addNext(fc2)
x2.addNext(fc2)
fc2.addNext(ac2)

ac2.addNext(fc3)
x3.addNext(fc3)
fc3.addNext(ac3)

ac3.addNextRecurrent(fc3)

ac3.addNext(loss1)

ac3.addNext(logits)
logits.addNext(sm)
sm.addNext(loss2)
```
<p align="justify">Once the structure of net is defined, it is necessary to initialize it, i.e., to initialize all the weights matrices. This is done easily:</p>

```python
my_nn = wbnn.NN("my neural network")
my_nn.add_inputs(x1, x2, x3)
my_nn.initialize()
```

### Train or fit the model

<p align="justify">Before training, we must have the training dataset prepared and formated with the structure WBNN understands. To this end, we will need two Python standard lists, one for the inputs and another for the desired outputs. The structure of both lists will be as follows:</p>

```python
# Features for different inputs and its time steps.
x1_t1 = np.random.rand(nb_instances, nb_feats_x1)
x1_t2 = np.random.rand(nb_instances, nb_feats_x1)

x2_t1 = np.random.rand(nb_instances, nb_feats_x2)
x2_t2 = np.random.rand(nb_instances, nb_feats_x2)

x3_t1 = np.random.rand(nb_instances, nb_feats_x3)
x3_t2 = np.random.rand(nb_instances, nb_feats_x3)

train_x = [
    [x1_t1, x2_t1, x3_t1], # inputs for time step 1
    [x1_t2, x2_t2, x3_t2]  # inputs for time step 2
]

# Expected outputs for different outputs on its time steps.
y1_t1 = np.random.rand(nb_instances, nb_labels_y1)
y1_t2 = np.random.rand(nb_instances, nb_labels_y1)

y2_t1 = np.random.rand(nb_instances, nb_labels_y2)
y2_t2 = np.random.rand(nb_instances, nb_labels_y2)

train_y = [
     [y1_t1, y2_t2], # outputs for time step 1
     [y1_t2, y2_t2]  # outputs for time step 1
]
```

<p align="justify">We can then fit the NN model with any optimizer defined in `wbnn.optimizers`. For example, we could choose Stochastic Gradient Descent (SGD).</p>

```python
sgd = wbnn.optimizers.SGD(my_nn, batch_size=128, nb_epochs=15,
                          lr_start=0.5, lr_end=0.5)
sgd.fit((train_x, train_y))
```

### Test the model

<p align="justify">Once the model is trained, we can check how good is the trained model in two different ways. The first one, is calculating the loss across testing dataset, and the second method is calculating the output of the input an  then applying some other function to predicted output with labels.</p>

```python
x_test = ... # Features for test dataset, equal to train dataset.
y_test = ... # True labels for test dataset, equal to train dataset.
```
```python
loss_test = my_nn.get_loss_of_data((x_test, y_test))
print("Loss on test dataset:", loss_test)
```
```python
pred_labels = my_nn.prop(x_test)
measure = own_function(pred_labels, y_test)
print("Own measure on test dataset:", measure)
```

### Saving and loading the model

The fitted model can easily saved with the `save()` function which needs a name to save it.

```python
my_nn.save("my_first_model")
```

And to load the saved model is very easy aswell.

```python
my_nn = wbnn.NN.load("my_first_model")
```

