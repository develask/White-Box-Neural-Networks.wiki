In order to test a Neural Network, we may want to track of some of the parameters over the time or iterations. To do that, we provide `logger` module.

To work with this module, first you need to import the module and tell it where to save the logs.

```python
from wbnn import logger
logs = logger.Logger('logs_folder')
```

Then there are 3 different types of plots, where its one has its own representation:

1. Scalar values.

```python
for i in range(1000):
    logs.scalar('scalar_name', sin(i*pi/500))
```

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/sinplot.png" ><br><br>
</div>


2. Histograms.

```python
for i in range(100,0,-1):
    init = wbnn.initializers.RandomNormal(mean=i/100, stddev=0.5+i/100)
    logs.histogram('hist_name', init.get((100,50)))
```

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/hisplot.png" ><br><br>
</div>

3. Images:

<div align="center">
  <img src="https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif" ><br><br>
</div>
