From the conference NIPS 2017.

Interesting paper.


***

# Introduction

The underlying idea is that the data we are working with lives in a manifold (a high dimensional one). We only dispose of some samples of this manifold. The neural network is trying to learn Coordinate System CS transformations going from the original representation *(0)* to one, after *L* layers, that will be useful for the task we will want to accomplish. 


First it shows that ResNets (Residual Neural Networks) are finite difference approximations to dynamical systems of ODEs (Ordinary Differential Equations).

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/deep-learning/ResNet.png" width="200" align="middle"> 

There are interconnections between the different layers. A standard feedforward NN (Neural Network) will have neurons at layer *(l)* connected with neurons at layer *(l+1)* for the different *(l)*. So:

- *x^{l+1}* := *f(x^{l};l)* 

where it follows that the *f()* function is a composition of an affine transformation and a non linear activation function as *tanh* or ReLU.

The ResNets can have connections as:

- *x^{l+1}* ~= *x^{l}* + *f(x^{l};l)Dt*
- *dx^{l}* := *x^{l+1}* - *x^{l}* ~= *f(x^{l};l)Dt*
 
where *Dt* is delta t. This is a first order forward difference approximation of a *C1* coordinate transformation and it has a *O(Dt)* error. 


