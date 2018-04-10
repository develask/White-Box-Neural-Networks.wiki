<img align="right" src="https://raw.githubusercontent.com/wiki/develask/White-Box-Neural-Networks/wbnn_logo.png" width="200" />

<p>&nbsp;</p>

<p align="justify"> This is the least important class in WBNN, and its purpose is to provide flexibility to the way the parameters of the layers are initialized at the beginning of the training procedure.  </p>

<p align="justify">To define an <code>Initializer</code>, its <code>get</code> needs to be defined. This method takes as input the shape of the tensor that we want to create and returns that tensor.   </p>