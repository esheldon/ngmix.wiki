# Creating Sheared Images

Metacalibration involves creating sheared versions of the images.
This involves deconvolving, shearing, and reconvolving.  In addition
the basic shear estimator should be measured from an image 
deconvolved and reconvolved, but not sheared.

The most basic approach is to symmetrize the PSF.  In that case
only 5 images are required
```
noshear: deconvolved and reconvolved, but not sheared
1p: sheared by +g1
1m: sheared by -g1
2p: sheared by +g2
2m: sheared by -g2
```
This can be accomplished with this simple code.
Suppose you have an `ngmix.Observation` object representing
an image of a galaxy, with associated PSF (see 
[basic fitting](https://github.com/esheldon/ngmix/wiki/Basic-fitting))
```python
import ngmix

types=['noshear','1p','1m','2p','2m']
obsdict = ngmix.metacal.get_all_metacal(obs, types=types, symmetrize_psf=True)
```
The `obsdict` is a dictionary holding `ngmix.Observation` for each of
the requested image types. One can then perform fits on
each of these images, and calculate the shear response.
```python
    results={}
    for key in odict:
        mobs = odict[key]
        fitter=... # use your favorite fitter
        res=fitter.get_result()
        results[key] = res

    # calculate response R11. The shear by default
    # is 0.01, so dgamma=0.02
    R11 = (results['1p']['g'][0] - results['1m']['g'][0])/0.02
    # etc.
```

You can also use a bootstrapper.  For example using the
maximum likelihood bootstrapper:
```python
boot = ngmix.bootstrap.MaxMetacalBootstrapper(obs)
psf_model='gauss'
gal_model='gauss'

# metacal specific parameters
metacal_pars={
    types: ['noshear','1p','1m','2p','2m'],
    symmetrize_psf: True,
}

# maximum likelihood fitter parameters
max_pars = {
     # use scipy.leastsq for the fitting
    'method': 'lm',

     # parameters for leastsq
    'lm_pars': {'maxfev': 2000},
}

Tguess=4.0  # size guess
prior=None  # you will want priors on real data!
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
