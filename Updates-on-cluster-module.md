### Current implementation
* See [Krause & Eifler (2017)](http://adsabs.harvard.edu/abs/2017MNRAS.470.2100K) for details.
* The observables is the number of clusters in a richness and redshift bin.
* The mass-observable scaling relation is modeled as ln M(lambda) = C_lambda + a_lambda ln(lambda/60) + b_lambda ln(1+z).
* The scatter is defined as \sigma_lnM|lambda and use a constant number.
* There is an incompleteness parameter: N -> c^i_lambdaN. Constant number across the richness and redshift.

### Short-term updates (by early 2018)
* Implement the mass-dependent mass-observable scatter, e.g., [Murata et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1707.01907).
* Off-centering effect on lensing signal. It might be already accounted for in the scatter, though.

### Long-term updates
* Add richness- and redshift-dependent projection effect P(lambda_proj|lambda_true): Eduardo Rozo is writing a paper about modeling the projection effect.
* Add richness- and redshift-dependent incompleteness P(lambda_obs|lambda_proj).
* Add 2-halo term, but we should take care of systematics from a bias model and assembly bias.