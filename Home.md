# White Box Neural Network
This Neural Network Tool consist on 2 files:
* **dnn.py**: Which contains the needed functions to work with neural networks.
* **layers.py**: Which contains each layer implementation.

This tool is very easy to use:

1. Import dnn module. It has to be at the same place with layer module, which is imported inside.

```python
import dnn
```

2. Create each layer. There are 3 types of layers on this tool:
   1. **Input**: The layer used to define where the inputs come.
   2. **Fully_Connected**: Normal layer.
   3. **LSTM**: LSTM layer implementation.
```python
inp_layer = dnn.layer.Input(dimension, "layer name")
fc_layer = dnn.Layer.Fully_Connected(output_dim, "sigmoid", "fc name")
lstm_layer = dnn.Layer.LSTM(num_cel, "lstm name")
```

3. Create conections between layers. Conections can be made with `addNext` and `addNextRecurrent` functions.
```python
inp_layer.addNext(fc_layer)
inp_layer.addNext(lstm_layer)
fc_layer.addNextRecurrent(fc_layer)
fc_layer.addNect(out_layer) # out_layer should be instanciated before
```

4. Instanciate a dnn module.
```python
nn = dnn.DNN("First Neural Network")
```

5. Add inputs layers to the network.
```python
nn.add_inputs(inp_layer)
```

6. Initialize the network.
```python
nn.initialize()
```

7. Pass the examples to train to the `SGD` function:
```python
nn.SGD(examples, batch_size, nb_epochs, lr_start, lr_end)
```

   The examples should have this architecture: [*time* [*inputs* `numpy matrix: shape = (feats, examples)` ] ]

8. Save the network
```python
nn.save("my_first_network")
```
