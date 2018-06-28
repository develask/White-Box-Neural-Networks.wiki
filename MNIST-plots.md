In order to see how `logger` module could be used with Neural Networks, we provide an example with MNIST problem (inside a examples folder).

In this example, we will see some uses of the plotting toolkit.

First, let's create a logger instance.

```python
logs = logger.Logger('logs')
```

Then, we define each layer of the Neural Network. Since the network will be fully sequential, we can define all the layers in a list to define the structure easier. We define the connections of the network. In this case, we also have a fully sequential net, i.e. with no parallel connections. Hence we can make the connections with this for loop.

```python
layers = [
        wbnn.layers.Input(784, "Input"),

        wbnn.layers.Convolution((28,28), (5,5), (1,1), 5, "conv1"),
        wbnn.layers.MaxPooling((5,24,24), (1,2,2), "pool1"),
        wbnn.layers.Activation("sigmoid", "ac1"),
        wbnn.layers.Dropout(0.2, "drp1"),

        wbnn.layers.Convolution((5,12,12), (5,3,3), (1,1,1), 10, "conv2"),
        wbnn.layers.MaxPooling((10,10,10), (1,2,2), "pool2"),
        wbnn.layers.Activation("sigmoid", "ac2"),
        wbnn.layers.Dropout(0.2, "drp2"),

        wbnn.layers.Fully_Connected(10, 'fc2'),
        wbnn.layers.Activation("softmax", "ac4"),

        wbnn.layers.Loss('ce1', 'loss')
]

for i in range(len(layers)-1):
        layers[i].addNext(layers[i+1])
```

Instantiate our Neural Network, tell the net which are its inputs, and initialize the Neural Network.

```python
nn = wbnn.NN("MNIST_convol_maxpool")
nn.add_inputs(layers[0])
nn.initialize()
```