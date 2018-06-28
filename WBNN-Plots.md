# Create logs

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
for i in range(100):
    init = wbnn.initializers.RandomNormal(mean=i/100, stddev=0.5+i/100)
    logs.histogram('hist_name', init.get((100,50)))
```

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/hisplot.png" ><br><br>
</div>

3. Images:

```python
arr = np.zeros((100,100))
for i in range(100):
    x = int(cos(2 * pi * i / 100) * 40) + 50
    y = int(sin(2 * pi * i / 100) * 40) + 50
    arr *= 0.9
    arr[x-5:x+5,y-5:y+5] = 1
    logs.image('image', arr)
```

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/image_circ.gif" ><br><br>
</div>

# See the plots created

The easiest way to see the plots is via gui interface:

```bash
wbnnplots logs_folder/
```

<div align="center">
  <a href='https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/video.mp4'  target="_blank"><img src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_plots/video.png" width="400px" ></a><br><br>
</div>

And the other way is saying only to plot the logs you want via shell command:

```bash
wbnnplotscmd logs_folder/scalar_scalar_name.dat
```


