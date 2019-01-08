# Creating Sheared Images

Metacalibration involves creating sheared versions of the images.
This involves deconvolving, shearing, and reconvolving by a new
function (a new PSF).  In addition the basic shear estimator should
be measured from an image deconvolved and reconvolved, but not sheared.

The simplest approach is to use a symmetric gaussian for
the reconvolution kernel.  This forces the PSF to be circular,
so no corrections for additive bias need be applied.  The parameters
of this Gaussian are chosen automatically within the code
such that the new PSF is strictly larger (smaller in K space) which
avoids problems with noise amplification in the deconvolution.

In that case only 5 images are required:
```
noshear: deconvolved and reconvolved, but not sheared
1p: sheared by +g1
1m: sheared by -g1
2p: sheared by +g2
2m: sheared by -g2
```
This can be accomplished with the following simple code.

Suppose you have an `ngmix.Observation` object representing
an image of a galaxy, with associated PSF (see 
[basic fitting](https://github.com/esheldon/ngmix/wiki/Basic-fitting))
```python
import ngmix

obsdict = ngmix.metacal.get_all_metacal(obs, psf='gauss')
```
The `obsdict` is a dictionary holding `ngmix.Observation` for each of
the requested image types. Note by sending psf='gauss' the minimal image
set listed above is returned `['noshear','1p','1m','2p','2m']`.  One can then
perform fits on each of these images, and calculate the shear response.
```python
results={}
for key in odict:
    mobs = odict[key]
    fitter=... # use your favorite fitter for both psf and object
    res=fitter.get_result()
    results[key] = res

# calculate response R11. The shear by default
# is 0.01, so dgamma=0.02
R11 = (results['1p']['g'][0] - results['1m']['g'][0])/0.02
R22 = (results['2p']['g'][1] - results['2m']['g'][1])/0.02
# etc.
```

A similar approach is to use `psf='fitgauss'` which fits the psf with
a gaussian and then "dilates" that psf to be larger and round.  This
is generally less noisy than the `psf='gauss'` approach but may not
work well for some psfs.

You can also use a bootstrapper to make the process simpler.  For example using the
maximum likelihood bootstrapper to generate the sheared images, and
fit both psf and object.
```python
boot = ngmix.bootstrap.MaxMetacalBootstrapper(obs)
psf_model='gauss'
gal_model='gauss'

# metacal specific parameters
metacal_pars={
    types: ['noshear','1p','1m','2p','2m'],
    psf: 'gauss',
}

# maximum likelihood fitter parameters
# parameters for the Levenberg-Marquardt fitter in scipy
lm_pars={'maxfev':2000, 'xtol':5.0e-5, 'ftol':5.0e-5}
max_pars = {
     # use scipy.leastsq for the fitting
    'method': 'lm',

     # parameters for leastsq
    'lm_pars': lm_pars,
}

Tguess=4.0*pixel_scale**2  # size guess in arcsec
prior=....  # Priors on parameters.  See below for a good example
ntry=2      # retry the fit twice
boot.fit_metacal(
    psf_model,
    gal_model,
    max_pars,
    Tguess,
    prior=prior, 
    ntry=ntry,
    metacal_pars=metacal_pars,
)

# result dictionary, keyed by the types in metacal_pars above
metacal_res = self.mcal_boot.get_metacal_result()

```
Note the keyword `prior=` has been sent here.  That is technically optional, but in practice it is needed because a prior on the likelihood stabilizes the fit, and metacal requires a stable fit.

The "prior" in no way needs to be accurate, but it should result in a stable fit.

An "informative" prior is needed on the ellipticity.  Informative here basically means it should be centrally concentrated and restrict the range of ellipticity to be within the unit circle. The prior does not need to match the real distribution of ellipticities, it just needs to be well behaved (see below for an example that works fine).  An informative prior may also be useful for the center; it should be smooth though, not a tophat.  Uninformative priors can be used on the size and flux.  Note that making a prior informative will never cause harm as long as it doesn't make the fit unstable; it just may cause you a little more work to decide exactly what to use.  An example of a bad prior would be one that "cut off" reasonable parts of the parameter space.

Here is an example
```python
# prior on ellipticity.  The details don't matter, as long
# as it regularizes the fit.  This one is from Bernstein & Armstrong 2014

g_sigma = 0.3
g_prior = ngmix.priors.GPriorBA(g_sigma)

# 2-d gaussian prior on the center
# row and column center (relative to the center of the jacobian, which would be zero)
# and the sigma of the gaussians

# units same as jacobian, probably arcsec
row, col = 0.0, 0.0
row_sigma, col_sigma = 0.263, 0.263 # pixel size of DES
cen_prior = ngmix.priors.CenPrior(row, col, row_sigma, col_sigma)

# T prior.  This one is flat, but another uninformative you might
# try is the two-sided error function (TwoSidedErf)

Tminval = -10.0 # arcsec squared
Tmaxval = 1.e6
T_prior = ngmix.priors.FlatPrior(Tminval, Tmaxval)

# similar for flux.  Make sure the bounds make sense for
# your images

Fminval = -1.e4
Fmaxval = 1.e9
F_prior = ngmix.priors.FlatPrior(Fminval, Fmaxval)

# now make a joint prior.  This one takes priors
# for each parameter separately
prior = ngmix.joint_prior.PriorSimpleSep(
    cen_prior,
    g_prior,
    T_prior,
    F_prior,
)
```
Note if you are fitting multiple bands at once, `F_prior` can be a list, one for each band