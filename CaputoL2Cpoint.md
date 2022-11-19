**`differint.CaputoL2Cpoint(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**

**Currently only available on experimental fork**

Calculate the Caputo derivative of a function at a point using the L2C method. A note: this method requires evaluation of the points f(domain_end + step size) and f(-step_size), and currently will only work if `f_name` is a callable function.

    Karniadakis, G.E.. (2019). Handbook of Fractional Calculus with Applications
    Volume 3: Numerical Methods. De Gruyter.

<ul>

`alpha` : float <br/>
The order of the differintegral to be computed. Must be between 0 and 2, but not 1.<br/>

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
L2C_poly = CaputoL2Cpoint(-0.5, lambda x: x**2 - 1)
L2C_sqrt = CaputoL2Cpoint(0.5, lambda x: np.sqrt(x), 0., 1., 100)
```
Results in `L2C_poly = -2.986188921066955` and `L2C_sqrt = 0.8293679384339202`.