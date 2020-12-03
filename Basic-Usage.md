# Basic usage of `KeplerRing`

This file gives the basic usage of the `KeplerRing` class used to evolve Keplerian rings in arbitrary potentials. We will consider the example of a single point mass (black hole) at the origin.

The examples will make use of the `binary_evolution` package, as well as `galpy`, `astropy`, `numpy`, and `matplotlib`. As `binary_evolution` is heavily reliant on `galpy`, knowledge of the latter is recommended.

```python
import numpy as np
import matplotlib.pyplot as plt
import astropy.units as u

from galpy.potential import KeplerPotential
from binary_evolution import KeplerRing, PointMass
from binary_evolution.tools import ecc_to_vel
```

We begin by defining a `galpy.Potential` object which will give the potential of the black hole. We use `astropy.units` to define the units of mass for `galpy`. 

```python
m_bh = 4e+6 # Black hole mass in solar masses
pot = KeplerPotential(amp=m_bh*u.solMass)
```

Equivalently, one can use the built-in `binary_evolution.PointMass` class which handles this step automatically.

```python
black_hole = PointMass(m_bh)
pot2 = black_hole.potential()
```

We now define a `KeplerRing` object. The class takes as parameters the initial eccentricity, inclination, ascending node, argument of pericentre, semi-major axis, and total mass of the inner binary (the Keplerian ring), as well as the initial cylindrical position and velocity for the outer orbit. The inner inclination is defined with respect to the Galactic plane, and NOT with respect to the outer orbital plane of the binary.

To simplify the calculations, a tool `ecc_to_vel` is included which determines the appropriate $v_\phi$ at pericentre to obtain a specific outer eccentricity. I will use this below.

```python
# Inner binary parameters
ecc = 0.05              # Eccentricity
inc = np.pi/4           # Inclination with respect to the z-axis
long_asc = 0            # Longitude of the ascending node
arg_peri = np.pi / 2    # Arugment of pericentre
m = 10                  # Total mass in solar masses
a_in = 30               # Semi-major axis in AU

# Outer binary parameters
ecc_out = 0             # Outer orbit eccentricity
inc_out = 0             # Outer orbit inclination
a_out = 0.1             # Outer semi-major axis in pc

# Start at pericentre
r = a_out * (1 - ecc_out)   # Spherical radius
R = r * np.cos(inc_out)     # Cylindrical radius
z = r * np.sin(inc_out)     # Cylindrical height

# Compute the correct v_phi at pericentre for the selected eccentricity and potential
v_phi = ecc_to_vel(pot, ecc_out, [R, z, 0])

# Define the KeplerRing
k = KeplerRing(ecc, inc, long_asc, arg_peri, [R, z, 0], [0, 0, v_phi], a=a_in, m=m)
```

Note that the code does not support arbitrary units at the moment. Above, the outer orbit is specified in parsecs and the inner orbit in AU. Time is specified in years. 

Now we can integrate as follows.

```python
ts = np.linspace(0, 1e+5, 1000) # Array of timesteps in years (integrate for 100,000 years, output 1,000 points)
k.integrate(ts, pot=pot)
```

```
galpyWarning: The behavior of Orbit member functions has changed in versions > 0.1 to return positions in kpc, velocities in km/s, energies and the Jacobi integral in (km/s)^2, the angular momentum o.L() and actions in km/s kpc, frequencies in 1/Gyr, and times and periods in Gyr if a distance and velocity scale was specified upon Orbit initialization with ro=...,vo=...; you can turn this off by specifying use_physical=False when calling the function (e.g., o=Orbit(...); o.R(use_physical=False)
```

We can then plot the outer orbit:

```python
R, z, phi = k.r(ts).T
x = R * np.cos(phi)
y = R * np.sin(phi)

plt.plot(x, y)
plt.xlabel('x (pc)')
plt.ylabel('y (pc)')
plt.show()
```

![](https://github.com/mwbub/binary-evolution/blob/tutorial/figures/xy.png)

We can also observe the Lidov-Kozai cycles by plotting the inner eccentricity and inclination:

```python
e = k.ecc(ts)
i = k.inc(ts)

plt.plot(ts, e)
plt.xlabel('t (years)')
plt.ylabel('e')
plt.show()

plt.plot(ts, i)
plt.xlabel('t (years)')
plt.ylabel('i')
plt.show()
```

![](https://github.com/mwbub/binary-evolution/blob/tutorial/figures/et.png)

![](https://github.com/mwbub/binary-evolution/blob/tutorial/figures/it.png)

Note that we can retrieve any variables at arbitrary times -- the code will automatically attempt to interpolate any values that were not specified in the original timestep array. However, it may be faster to get values at times in the original timestep array.

There are many other options available. For example, to integrate with relativistic precession of the inner orbit, simply set `relativity=True` when integrating. See the code documentation for the details. 

More complicated potentials can be made using `galpy`, which is documented here: https://docs.galpy.org/en/v1.6.0/.