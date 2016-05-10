## Example using EM

We will use a helper class `EMRunner`, which will generate full
gaussian mixture guesses based on a guess for the size. We assume
the user already has an `Observation`
```python
import ngmix
from ngmix.bootstrap import EMRunner

ngauss = 3    # number of gaussians to fit
Tguess = 4.0  # Ixx+Iyy in units defined by the wcs
ntry   = 5    # how many times to try with different random
              # guesses based on Tguess

em_pars={'maxiter':1000, 'tol':1.0e-6}

runner=EMRunner(obs, Tguess, ngauss, em_pars)

runner.go(ntry=ntry)

fitter=runner.get_fitter()
res=fitter.get_result()
print("""
flags:   %(flags)d
numiter: %(numiter)d
fdiff:   %(fdiff)g
""" % res)

if res['flags'] != 0:
    print('an error occured with flags:',res['flags'])
else:

    # get a ngmix.GMix object
    gmix=runner.get_gmix()

    # get the full parametrization as an array.  Note EM does
    # not normalize the p values to give the total
    # flux
    #
    # [ p1, row1, col1, irr1, irc1, icc1,
    #   p2, row2, col2, irr2, irc2, icc2,
    #   p3, row3, col3, irr3, irc3, icc3 ]

    pars=gmix.get_full_pars()
```
