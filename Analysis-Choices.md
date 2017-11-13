### Analysis Choices

## Scales, Redshifts

* l_min=30, l_max=5000 (also one run with more conservative scales, e.g. l_max=2000), 15 bins log space
* Redshift Distribution (see https://github.com/CosmoLike/WFIRST_forecasts/wiki/Survey-Scenarios-and-Redshift-Distributions and http://www.wfirst-hls-cosmology.org/products/ )

## Cosmology

### Fiducial cosmology (following Planck_15_TT_TE_EE_lowP), Priors are in brackets
* Omega_m   = 0.3156, flat[0.1 ; 0.6]
* Omega_v   = 1- Omega_m (assume flat Universe)
* sigma_8   = 0.831, flat [0.6 ; 0.95]
* n_spec    = 0.9645, flat [0.85 ; 1.06]  
* w0        =-1., flat[-2.0 ; 0.0]
* wa        =0., flat[-2.5 ; 2.5]
* Omega_b   =0.0491685, flat[0.04 ; 0.055]
* h0        =0.6727, flat[0.6 ; 0.76]

* mu        =0.0, flat[-4 ; 4]
* Sigma     =0.0, flat[-4 ; 4]

## Systematics: 
### Fiducial numbers and priors in brackets

* galaxy bias (10 free linear galaxy bias parameters, 1 per tomographic bin): 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.0, 2.1, 2.2 [0.8;3.0]
* source/lens photo-z (10 free Gaussian photo-z means, 1 per tomographic bin, Gaussian priors , 1-sigma in brackets): 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0 [0.002]
* source/lens photo-z sigma (1 free sigma-z for all 10 tomographic bins, Gaussian prior brackets): 0.002 [0.002]
* shear calibration (10 free parameters, 1 per tomographic bin, Gaussian prior in brackets): 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0 [0.004]
* Intrinsic Alignment (A_IA, beta, eta, eta_high_z, 6 luminosity function parameters see Krause, Eifler, Blazek 2016): 5.92 [0;10], 1.1 [-1;3], -0.47 [-3; 3], 0.0 [-1,1], 0.0 G(0.05), 0.0 G(0.5), 0.0 G(0.5), 0.0 G(0.1), 0.0 G(0.5), 0.0 G(0.5) 
* Cluster Mass Observable Relation (MO_norm+log(1.e+14*0.7), MO_z-slope, MO_obs-scatter, 4 completeness): 1.72 G(1.0), 1.08 G(0.1), 0.25 G(0.1),0.9 G(0.05) 

