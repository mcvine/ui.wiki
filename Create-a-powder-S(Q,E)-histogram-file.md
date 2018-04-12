A powder S(Q,E) histogram file could be use in MCViNE simulations as a kernel.
It can be created from numpy arrays of Q axis, E axis, and intensity and squared-errorbar array.
Here is an example:

```
import histogram.hdf as hh, histogram as H
Q = np.load("data/Al-iqe-Q.npy") 
E = np.load("data/Al-iqe-E.npy") 
I = np.load("data/Al-iqe-I.npy") # 2D array of intensities
E2 = np.load("data/Al-iqe-E2.npy") # 2D array of errorbar squares

# create a histogram object from the numpy arrays
iqehist = H.histogram('IQE', [('Q', Q, '1./angstrom'), ('E', E, 'meV')], data=I, errors=E2)

# save to hdf5 file
hh.dump(iqehist, 'iqe.h5')
```