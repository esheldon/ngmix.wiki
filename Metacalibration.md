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
[basic fitting](https://github.com/esheldon/ngmix/wiki/Basic-fitting)
```python
import ngmix

types=['noshear','1p','1m','2p','2m']
obsdict = ngmix.metacal.get_all_metacal(obs, types=types, symmetrize_psf=True)
```
The `obsdict` is a dictionary holding `ngmix.Observation` for each of
the requested image types