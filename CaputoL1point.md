**`differint.CaputoL1point(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**

**Currently only available on experimental fork**

Calculate the Caputo derivative of a function at a point using the L1 method.

    Karniadakis, G.E.. (2019). Handbook of Fractional Calculus with Applications
    Volume 3: Numerical Methods. De Gruyter.

<ul>

`alpha` : float <br/>
The order of the differintegral to be computed. Must be between 0 and 1.<br/>

`f_name` : function handle, lambda function, list, or 1d-array of function values<br/>
This is the function to be differintegrated.<br/>

`domain_start` : float<br/>
The left-endpoint of the function domain. Default value is 0.<br/>

`domain_end` : float<br/>
The right-endpoint of the function domain. Default value is 1.<br/>

`num_points` : integer<br/>
The number of points in the domain. Default value is 100.<br/>

</ul>

### Examples
```Python
L1_poly = CaputoL1point(-0.5, lambda x: x**2 - 1)
L1_sqrt = CaputoL1point(0.5, lambda x: np.sqrt(x), 0., 1., 100)
```
Results in `L1_poly = -3.0094777933936894` and `L1_sqrt = 0.8863462182940115`.