Authors: Michael Hauser, Sean Gunn, Samer Saab Jr, Asok Ray

From: NIPS 2018

***

# Introduction

The paper defines a state space representation of a Residual Neural Net (ResNets). This paper is based partially on the previous work of M Hauser [[myNotes]](https://github.com/tobias-liaudat/wikiTobi/wiki/Principles-of-Riemannian-Geometry-in-Neural-Networks-%5BMichael-Hauser,-Asok-Ray%5D) where he stars analyzing the smoothness of the coordinate transformation, spoken in terms of Riemannian Geometry, or the neural net.

During the whole paper, only dense networks are treated.

In this paper they formulate the state space model for a *Ck* smooth ResNet. They go through the steps for the general case and then in particular for k=3 to clarify the procedure.

# Main results

They check that by defining the state space model of *Ck* smoothness they can explain the behavior of some ResNets. In particular, why a *C1* architecture cannot linearly separate a given dataset while a *C2* architecture can. The first architecture has only one state variable while the second architecture has two, always maintaining the same number of layers and the width of the network.

Imposing a *Ck* smooth architecture will have a *kth* order system for each of the network layer mapping to *R^{k x d}* instead of *R^{d}* for the case of *C1*. This means that the weight matrix for transforming the *equivalent* first order system is *k d x k d*, so that we need to learn 1/k^2 as many parameters to maintain the same embedding dimension when compared to *C1* smoothness.

Finally, they also check (numerically) that the perturbation approach they take is valid when using a high order of smoothness. The perturbation expansion they want to validate is the following one:

*x^{l+1} = x^{l} + sigma^{l}(x^{l}) dl + O(dl^2)* (*sigma* is the activation function and *dl* is the "discretization step")
 

# Ideas
Elements of Control theory (work with systems with state space representations) --> Residual Neural Nets :o

