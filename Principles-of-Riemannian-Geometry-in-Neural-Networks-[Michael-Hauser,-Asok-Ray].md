**From the conference NIPS 2017.**

**Interesting paper.**


***

# Introduction

The underlying idea is that the data we are working with lives in a manifold (a high dimensional one). We only dispose of some samples of this manifold. The neural network is trying to learn Coordinate System CS transformations going from the original representation *(0)* to one, after *L* layers, that will be useful for the task we will want to accomplish. For example, the last CS should be able to represent the data manifold in a way that is possible to linearly separate its classes by hyperplanes.

# Ideas

First it shows that ResNets (Residual Neural Networks) are finite difference approximations to dynamical systems of ODEs (Ordinary Differential Equations).

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/deep-learning/ResNet.png" width="200" align="middle"> 

There are interconnections between the different layers. A standard feedforward NN (Neural Network) will have neurons at layer *(l)* connected with neurons at layer *(l+1)* for the different *(l)*. So:

- *x^{l+1}* := *f(x^{l};l)* 

where it follows that the *f()* function is a composition of an affine transformation and a non linear activation function as *tanh* or ReLU.

The ResNets can have connections as:

- *x^{l+1}* ~= *x^{l}* + *f(x^{l};l)Dt*
- *dx^{l}* := *x^{l+1}* - *x^{l}* ~= *f(x^{l};l)Dt*
 
where *Dt* is delta t. This is a first order forward difference approximation of a *C1* coordinate transformation and it has a *O(Dt)* error. It is possible to write *k*th order approximations using finite differences and use them to approximate *Ck* coordinate transformations.

# Riemannian metric tensor learned by the NN

The last layer of the network, the output coordinates, are the ones we wish to have. In other words, an output CS that gives points of similar classes near (depending on a given distance) although the same points might be far on the input CS. The authors this output CS generally tends to be a flattened representation of the data, so they propose an Euclidean metric as follows:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/deep-learning/riemannian-metric-tensor-last.png" width="300" align="middle"> 

Then, we can write the coordinate transformations:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/deep-learning/riemannian-metric-tensor.png" width="600" align="middle"> 

The above recursive formula can be written as a backpropagated tensor:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/deep-learning/riemannian-metric-tensor-backprop.png" width="500" align="middle"> 

where the Jacobian in the case for *C1* is:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/deep-learning/riemannian-metric-tensor-jacobian.png" width="500" align="middle"> 

Finally, the backpropagation from *L* to any layer *l* writes:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/deep-learning/riemannian-metric-tensor-backprop-total.png" width="600" align="middle"> 

where *z^{l+1}* := *W^{l}* *x^{l}* + *b^{l}*.


***

This looks good as we can represent the linear element *eta_{ab}* in the CS of any layer.

**Doubt: Not clear why the output metric has to be the standard Euclidean metric.**


# Formal formulation

The previous ideas are abstractly formulated as *Lie Group actions on the metric fibre bundle*. The backpropagation is explained as a sequence of right Lie Group actions. 

**I should go deeper into Lie Group actions to understand this formal abstraction.**


# Numerical experiments

The NN where implemented in Theano. Unluckily there in no available implementation of the experiments, neither on the author's github (that was not found).

There are some experiments playing with different variables of the problem. For example:

- The *k*th order of smoothness.

- Showing how the Euclidean grid is deformed by the CS transformations.

- How the batch size affects the *connectedness* of the manifold. If the number of samples used (batch size) is too small, when using a stochastic gradient descend, the manifold represented is not sufficiently sampled and parts that should be connected disconnect with the transformations. On the other side, if more samples are used, the manifold rest connected but the training is slower.

- The number of layers used in the network. The number of layer is more complex than a parametrization of the *Dt* (step) as seen before due to the non linearity. However, it is still related and if a small number of layers is used, the *Dt* is too large to properly separate the data. (Taking this with a *lot* of *precaution*, it can be *though
* as the discretization step of a finite difference approximation.


# To end

- The first author PhD thesis has the same name and is found [here](https://etda.libraries.psu.edu/files/final_submissions/16818)).

- There is another interesting [paper](https://arxiv.org/pdf/1806.03751.pdf) of the author where they give a state space representation of the Deep NN.
