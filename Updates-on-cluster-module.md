### Current implementation
* See [Krause & Eifler (2017)](http://adsabs.harvard.edu/abs/2017MNRAS.470.2100K) for details.
* The observables is the number of clusters in a richness and redshift bin.
* The mass-observable scaling relation is modeled as ln M(lambda) = C_lambda + a_lambda ln(lambda/60) + b_lambda ln(1+z).
* The scatter is defined as \sigma_lnM|lambda and use a constant number.
* There is a incompleteness parameter c^i_lambda.

### Short-term updates (by early 2018)
* Implement mass-dependent mass-observable scatter
* Off-centering effect on lensing signal

### Long-term updates
* Can off-centering effect be separated out from the mass-dependent mass-observable scatter?
* Add projection effect P(lambda_proj|lambda_true).
* Add incompleteness P(lambda_obs|lambda_proj).