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

### Parameterization for the WFIRST forecast paper (planned early 2018)
* Cluster sample
   * mass function convolved with an MOR.
   * Assume we use SZ clusters identified in SPT-3G, and then use richness measured by WFIRST. In practice, we'll use the richness function with the richness cut that corresponds to M500c = 10^14 Msun (M_200m\~10^14 Msun/h; see Fig.4 in [the SPT-3G overview paper](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1407.2973) which is attached below). This might sound a bit awkward, but the SZ selection would avoid systematics in an optical cluster finder due to disturbed clusters at high redshifts, and is the best way to use the current machenary of CosmoLike. In the future, we could implement multi-variance MOR. Note that the mass threshold is the same as the CMB-S4 prediction. This is because the noise level of both surveys are almost the same (a few uK arcmin). I attached the Fig. 37 in [the CMB-S4 Science Book](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1610.02743), which shows the mass threshold in the CMB-S4 case. Note that M_200m\~10^14 Msun/h corresponds to N\~10.
![SPT-3G projection](images/SPT-3G_projection.png)
![CMB-S4 projection](images/CMB-S4_projection.png)
   * We assume the complete overlap with SPT-3G. Even if there is not full overlap, CMB-S4 will cover it anyway.
   * Richness bin: [10, 20],[20, 30], [30, 40], [40, 55], [55, 100] cf) [Murata et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1707.01907) and [Simet et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1603.06953)
   * Redshift bin: [0.1, 0.4], [0.4, 0.7], [0.7, 1.0], [1.0, 1.5], [1.5, 2.0]
       * It is not clear if constraints are improved by using z>1, given that S/N would be low. See if cosmological constraints are improved when we include high redshift bins. Also the fraction of disturbed clusters might be large at high redshifts, which might cause systematic effects on a cluster finder.
* Scaling relation option 1: forward model scaling relations with the mass-dependent scatter derived by [Murata et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1707.01907). We add the redshift dependence to the mean relation. M_pivot is 3x10^14 M_sun/h. The following numbers are derived from redMaPPer, so it's quite low redshift (0.1 < z < 0.33) compared to WFIRST, but I do not know better sample than this.
   * ln lambda(M) = A + B ln(M/M_pivot)  + C ln(1+z)
      * fiducial values: A=3.2, B=1.0, C=0.0
      * prior: flat A=[0.5, 5.0], B=[0.0, 2.0], C=[-0.5, 0.5]
      * A and B are from [Murata et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1707.01907). C is from [Krause & Eifler (2017)](http://adsabs.harvard.edu/abs/2017MNRAS.470.2100K).
   * sigma_ln lambda|M = sigma_0 + q ln(M/M_pivot)
      * fiducial values: sigma_0=0.45, q=-0.15
      * prior: flat signm_0=[0.0, 1.5], q=[-1.5, 1.5]
      * These are from [Murata et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1707.01907).
   * Or we could use sigma_ln lambda|M with Poisson + Gaussian suggested by Eduardo to avoid long-tail at the low mass end due to log-normal scatter. TBD.
* Scaling relation option 2: HSC cluster catalog paper [Oguri et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1701.00818) derived an N->M scaling relation (not M->N) with the 0.1 < z < 1.1 cluster sample based on mocks, although the scaling relation was not derived as a function of redshift and the scatter is not mass dependent. The mean relation can be converted to the M->N relation, and use the mass dependence derived by [Murata et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1707.01907)?
* Include off-centering in lensing signal assuming Gaussian as in [Murata et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1707.01907).
   * The fraction of off-centered clusters for each redshift bin (f_cen, i) and Off-centering scale relative to aperture radius which is defined as R=1.0*(lamnda/100)**0.2 [Mpc/h] (alpha_off). Note that alpha_off is shared by all the redshift bins.
      * fiducial values: f_cen=0.5, alpha_off=0.08
      * prior: flat f_cen=[0., 1.0], alpha_off=[10^-4, 1.0]
      * These are from [Murata et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1707.01907).
* Incompleteness option 1: incompleteness parameter for each redshift bin c_i. Should we use the one as a function of redshift and richness?
   * fiducial values: c_i=0.9
   * prior: Gaussian with sigma=0.05 and with a flat prior c_i<1
   * These are from [Krause & Eifler (2017)](http://adsabs.harvard.edu/abs/2017MNRAS.470.2100K).
* Incompleteness option 2: Use those derived in the HSC cluster catalog paper ([Oguri et al. (2017)](http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1701.00818)), which is the function of mass and redshift (only two redshift bins, though). WFIRST will go deeper, but is it okay to use them, since we can at least introduce the mass and redshift dependence.