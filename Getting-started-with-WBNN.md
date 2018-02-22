## Downloading and installing WBNN

To download this tookit first clone the GitHub project. This can be done via the online interface or running the command below in the folder you want to keep the code:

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

Then, if we want to train a new NN, we need to define its architecture: the layers and the connections between them. For example, if we were about to train a Standard Feedforward NN with 2 hiddden layers:

```python
# Define layers
x = wbnn.layers.Input(input_size, "name for the input layer")

fc1 = wbnn.layers.Fully_Connected(hidden_size_1, "another name")
ac1 = wbnn.layers.Activation("sigmoid", "sigmoidal activation applied")

fc2 = wbnn.layers.Fully_Connected(hidden_size_2, "Ina")
ac2 = wbnn.layers.Activation("relu", "a ReLU here")

logits = wbnn.layers.Fully_Connected(output_dim, "logits layer")
sm = wbnn.layers.Activation("softmax", "this is the last  layer")

loss = wbnn.layers.Loss("ce1", "cross entropy loss")

# Define connections between the layers
x.addNext()
x.addNext()
```




