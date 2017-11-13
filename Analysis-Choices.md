### Analysis Choices

## Scales, Redshifts

* l_min=30, l_max=5000 (also one run with more conservative scales, e.g. l_max=2000), 15 bins log space
* Redshift Distribution (see https://github.com/CosmoLike/WFIRST_forecasts/wiki/Survey-Scenarios-and-Redshift-Distributions and http://www.wfirst-hls-cosmology.org/products/ )
* IMPORTANT: Analysis assumes that source and lens sample are the same, which has the advantage of using 11 photo-z uncertainty parameters instead of 22.

## Cosmology

### Fiducial cosmology (following Planck_15_TT_TE_EE_lowP), Priors are in brackets F=flat prior, G=Gaussian prior
* Omega_m   = 0.3156, F[0.1 ; 0.6]
* Omega_v   = 1- Omega_m (assume flat Universe)
* sigma_8   = 0.831,  F[0.6 ; 0.95]
* n_spec    = 0.9645, F[0.85 ; 1.06]  
* w0        =-1., F[-2.0 ; 0.0]
* wa        =0., F[-2.5 ; 2.5]
* Omega_b   =0.0491685, F[0.04 ; 0.055]
* h0        =0.6727, F[0.6 ; 0.76]

* mu        =0.0, F[-4 ; 4]
* Sigma     =0.0, F[-4 ; 4]

## Systematics: 
### Fiducial numbers and priors in brackets

* galaxy bias (10 free linear galaxy bias parameters, 1 per tomographic bin): 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.0, 2.1, 2.2 F[0.8;3.0]
* source/lens photo-z (10 free Gaussian photo-z means, 1 per tomographic bin, Gaussian priors , 1-sigma in brackets): 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0 G[0.002]
* source/lens photo-z sigma (1 free sigma-z for all 10 tomographic bins, Gaussian prior brackets): 0.002 G[0.002]
* shear calibration (10 free parameters, 1 per tomographic bin, Gaussian prior in brackets): 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0 G[0.004]
* Intrinsic Alignment (A_IA, beta, eta, eta_high_z, 6 luminosity function parameters see Krause, Eifler, Blazek 2016): 5.92 F[0;10], 1.1 F[-1;3], -0.47 F[-3; 3], 0.0 F[-1,1], 0.0 G[0.05], 0.0 G[0.5], 0.0 G[0.5], 0.0 G[0.1], 0.0 G[0.5], 0.0 G[0.5] 
* Cluster Mass Observable Relation (MO_norm+log(1.e+14*0.7), MO_z-slope, MO_obs-scatter, 4 completeness): 1.72 G[1.0], 1.08 G[0.1], 0.25 G[0.1],0.9 G[0.05] 

