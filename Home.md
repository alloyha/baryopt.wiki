Welcome to the Barycenter method wiki!

# Overview

This is a WIP wiki. This repository implements the method described on https://arxiv.org/abs/1801.10533. The method is categorized as a direct optimization method for not requiring the function gradient but only punctual evaluation. 

In its batch version, for a collection of investigation points, in words, take the weighted average of x-coordinates by the exponential of the negative value from respective function value multiplied by a constant (method hyperparameter), and provides the optimum value for such points. 

Intuitively, the optimum point stays within the convex hull of provided points. Therefore, to compensate this weakness, the method also has its recursive version, which requires an initial point, arbitrary for a generic application, and considers a "curiosity factor", which increment the barycenter found on previous iteration by a gaussian variable with known mean and standard deviation. Then, the method, given required constants, has an asymptotic behaviour, reassembling classical gradient methods like Newton-Raphson, Conjugate Gradients or Descendent Gradient.

For instance, consider a noisy objective function and hence, it might be necessary to explore the neighborhood of found solution to assure optimality and discard noise effects. For such, one implements a relaxation factor <img src="https://latex.codecogs.com/gif.latex?\lambda" title="\lambda"/>.
