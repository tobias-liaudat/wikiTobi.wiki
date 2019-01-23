# Introduction

*u* is a nonnegative Radon measure with finite mass. 

This paper proposes a new variational method for imaging (mostly denoising in this case) where the "energy" function reads:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-1.png" width="350" align="middle"> 

where *u_0* is the observed noisy image, *u* is the denoised image, and:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-2.png" width="500" align="middle"> 

and is related to the Kantorovich-Rubinstein duality concerning the W_1(u,v) distance as follows:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-3.png" width="450" align="middle"> 

This expression can be used to define a norm:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-4.png" width="400" align="middle"> 

and if we parametrize it we arrive to the KR norm:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-6.png" width="400" align="middle"> 


***

We can work around the expression of the KR norm going through the dual using the Fenchel-Rockefeller theorem arriving to the next formula:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-7.png" width="500" align="middle"> 

*Sigma* is a convex, open and bounded domain contained in *R^n* and *W^{1,1}* is the space of vector fields in *L1(Sigma,R^n)* that have its divergence in *L1(Sigma)*.

# KR-TV denoising

Depending on the form of the KR norm used there are two different KR-TV formulations for solving the original variational problem:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-1.png" width="350" align="middle"> 

- **Primal formulation:**

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-8.png" width="400" align="middle"> 

- **Dual formulation (or cascading):**

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-11.png" width="400" align="middle"> 


This denoising formulation can also be seen as a generalization of the L1-TV denoising, when fixing the parameter *lambda2* to infinity as seen:

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-10.png" width="500" align="middle"> 

Some characteristics of the KR-TV denoising:

- For small *lambda1* one recovers a constant solution (makes sense seeing the cascade formulation.
- If parameters *lambda1* and *lambda2* are large enough one recovers the original noisy image.
- The KR-TV has mass preservation in contrast to the L1-TV

<img src="https://github.com/tobias-liaudat/wikiTobi/blob/master/images/optimal-transport/imaging-with-KR/KR-9.png" width="300" align="middle"> 


