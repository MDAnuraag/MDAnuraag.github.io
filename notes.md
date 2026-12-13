---
layout: page
title: Notes
permalink: /notes/
lede: Short working notes behind the projects.
redirect_from:
  - /reading-ledger/
  - /notes/good-fits/
  - /notes/spectra-constraints/
  - /notes/averaging/
  - /notes/simulation-not-deployment/
  - /notes/measurement-not-control/
---

<div class="postits">

<div class="postit" markdown="1">
A small residual says the model is consistent with the data. Another parameter set may fit just as well.
</div>

<div class="postit" markdown="1">
Before reporting a fitted parameter, look at the singular values of the Jacobian $J=\partial y_{\mathrm{model}}/\partial\theta$. Small ones mark directions the data cannot pin down.
</div>

<div class="postit" markdown="1">
Parameter covariance goes as
$$
\mathrm{Cov}(\hat\theta)\approx\sigma^2\,(J^TJ)^{-1}
$$
so uncertainty along a direction grows as $1/\sigma_i$.
</div>

<div class="postit" markdown="1">
A spectrum averages over depth, angle, disorder and instrument bandwidth. Many structures give the same one.
</div>

<div class="postit" markdown="1">
$$
\langle\alpha\rangle=\frac1V\int_V\alpha(\mathbf r)\,dV
$$
Say what was averaged and which variable got lost.
</div>

<div class="postit" markdown="1">
Regularization trades variance for bias:
$$
\hat x_\lambda=\arg\min_x\ \|Ax-y\|^2+\lambda\|x\|^2
$$
Report $\lambda$ and how it was chosen.
</div>

<div class="postit" markdown="1">
$\kappa(A)=\sigma_1/\sigma_n$ bounds how much noise in $y$ shows up in $\hat x$. Mean field strength says little; the correlation between columns of $A$ says more.
</div>

<div class="postit" markdown="1">
A simulation is evidence inside its assumptions. Perturb the assumptions and see what survives.
</div>

<div class="postit" markdown="1">
Sample at more than twice the highest frequency in the signal. Anything above that folds onto a lower one.
</div>

<div class="postit" markdown="1">
White noise in $y$ is not white in $\hat x$ after the inversion. Check the residual's spectrum.
</div>

<div class="postit" markdown="1">
For process control a signal needs to be repeatable, stable, and tied to a decision. In the RCWA fit, trench depth held up under bounds and secondary geometry did not, so depth is the one to monitor.
</div>

</div>
