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

Load the training/test examples. This needs prepare_MNIST.py to be run. We sort the test images because then we will see some amazing plots.

```python
train_inputs = [[np.load("./data/train_images.npy")]]
train_outputs = [[np.load("./data/train_labels.npy")]]

test_inputs = np.load("./data/t10k_images.npy")
test_outputs = np.load("./data/t10k_labels.npy")

indexes = np.concatenate([np.where(test_outputs[:,i] == 1)[0] for i in range(10)],axis=0)
test_inputs = [[test_inputs[indexes,:]]]
test_outputs = [[test_outputs[indexes,:]]]
```

Initialize the SGD and define its hyperparameters.

```python
sgd = wbnn.optimizers.SGD(nn, batch_size=128, nb_epochs=50, lr_start=1, lr_end=0.5)
```

Before training the NN, we define an (optional) function that will be called every epoch. This one will display the training and test loss in each epoch. Note that this function needs the epoch, the optimizer, and the training loss arguments. The reason of the latter is to have access to the training loss without computing it explicitely, since we have already computed and kept it at the end of each epoch. It is not exactly as computing it at the end but is orientative enough. We also log some values, first of all development loss value and then some images of the outputs and convolutions weights.

```python
def function_for_each_epoch(epoch, optimizer, loss_train):
        loss_dev = optimizer.net.get_loss_of_data((test_inputs, test_outputs))
        print("Epoch: "+str(epoch))
        print("\tTrain loss: "+str(loss_train))
        print("\tTest loss:  "+str(loss_dev))
        # In this case we will make partial saves each 10 epochs
        logs.scalar('dev_loss', loss_dev)
        idx = int(np.random.rand() * 1000)

        logs.image('conv1', layers[3].get_Output())
        logs.image('conv2', layers[7].get_Output())
        logs.image('softmax', layers[10].get_Output())

        for i in range(10):
                logs.image('image '+str(i),
                           layers[0].get_Output()[i*1000+idx,:].reshape(28,28))
                for f in range(5):
                        logs.image('conv1_'+str(f)+' '+str(i),
                            layers[3].get_Output()[i*1000+idx,:].reshape(5,12,12)[f,...])

        for f in range(5):
                logs.image('conv1_'+str(f)+' f', layers[1].W[f])

        for f in range(10):
                logs.image('conv2_'+str(f)+' f', layers[5].W[f])
```

For login purposes, we define a funtion that will call each minibatch. Inside this function, we will log learning rate value, train loss value and weight, bias and their gradients for each layer.

```python
def function_for_each_minibatch(epoch, optimizer, loss_train):
        logs.scalar('lr_value', optimizer.lr)
        logs.scalar('train_loss', loss_train)
        for l in layers:
                if 'conv' in l.name or 'fc' in l.name:
                        logs.histogram(l.name+"_W", np.concatenate(l.W, axis=0))
                        logs.histogram(l.name+"_b", l.b)
                        logs.histogram(l.name+"_W_grad", np.concatenate(l.W_grad,axis=0))
                        logs.histogram(l.name+"_b_grad", l.b_grad)
```
Once we train the net with our toolkit...
```python
sgd.fit((train_inputs, train_outputs),
     func_ep=function_for_each_epoch,
     func_mb=function_for_each_minibatch)
```

Now we can see what the net actually do. To open plots GUI:

```bash
wbnnplots logs/
```

And we will see a window like this. We can configure plots side with different tabs for different plots.

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/app.png" ><br><br>
</div>

In this plot we can figure out how the model had learned over the iterations.

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/MNIST_scalars.png" ><br><br>
</div>

With the histogram view, we can plot the weights and gradieds distribution over the iterations.

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/MNIST_histograms.png" ><br><br>
</div>

The image view is usefull to see how the model learns patterns on the outputs. In the image bellow we can see how test partition is outputed on each layers. Instances are sorted by label, this is why we can find patterns horizontally.

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/MNIST_outputs.png" ><br><br>
</div>

In the last picture we can figure out witch patterns the net extract over the first convolution with each filter.

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/MNIST_numbers.png" ><br><br>
</div>
