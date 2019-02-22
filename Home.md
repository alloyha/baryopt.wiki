Welcome to the Barycenter method wiki!

# Theoretical guideline

This repository implements the method described on https://arxiv.org/abs/1801.10533. The method is categorized as a direct optimization method for not requiring the function gradient but only punctual evaluation. 

in words, its batch version, given a collection of investigation points, takes the weighted average of x-coordinates by the exponential of the negative value from respective function value multiplied by a constant (method hyperparameter), and provides the optimum value for such points. 

Intuitively, the optimum point stays within the convex hull of provided points. Therefore, to compensate this weakness, the method also has its recursive version, which requires an initial point, arbitrary for a generic application, and considers a "curiosity factor", which increment the barycenter found on previous iteration by a gaussian variable with known mean and standard deviation. One can "help" the curiosity factor by providing as mean for the gaussian variable a value proportional i.e. <img src="https://latex.codecogs.com/gif.latex?\zeta" title="\zeta"/>, to previous barycenter step. When not, then <img src="https://latex.codecogs.com/gif.latex?\zeta=0" title="\zeta=0"/>  The method, given required constants, has an asymptotic behaviour, reassembling classical gradient methods like Newton-Raphson, Conjugate Gradients or Descending Gradient.

Finally, consider a noisy objective function and hence, it might be necessary to explore the neighborhood of found solution to assure optimality and discard noise effects. For such, one implements a relaxation factor <img src="https://latex.codecogs.com/gif.latex?\lambda" title="\lambda"/>.


# How to use

This tutorial is for Linux users. The first step is to clone the repository on desired machine. For such, navigate to a folder one wants to clone it and, on terminal, type:

```
git clone git@github.com:brunolnetto/baryopt.git
```

Open Matlab and add the files on its path by typing

```
addpath('$BARYOPT_PATH')
savepath
```

The string '$BARYOPT_PATH' stands for the path one cloned the repository. Then, one can access the files from wherever the project requires.

So far, the author implements the optimization of a convex function <img src="https://latex.codecogs.com/gif.latex?J&space;=&space;x^2&space;&plus;&space;y^2" title="J = x^2 + y^2" /> [here](https://github.com/brunolnetto/baryopt/blob/master/minimal.m). The hyperparameters described on section "Overview" were iteratively chosen: one must caution to avoid overflow of solution due exponential; moreover, depending of the number of iterations required on the method, it may not suffice to obtain desired precision. 

The script implements both batch and recursive vesions of the method. As investigation points, the author chooses an uniform distribution of points over [-10, 10]x[-10, 10]. Furthermore, considers a <img src="https://latex.codecogs.com/gif.latex?\gamma" title="\gamma" /> factor, namely shape factor, proposed by Guilherme Scabin [here]( http://www.swge.inf.br/cba2014/anais/PDF/1569927713.pdf). For instance, consider only the method originally proposed on article mentioned on section "Overview" i.e. 'normal.

Finnally, the script plots the contour of the function and each step the method takes to reach a neighborhood  of the optimum point.