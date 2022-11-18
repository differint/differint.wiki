**`differint.GLpoint(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**



Computes the GL fractional derivative of a function at a point, given by `domain_end`.

<ul>

`alpha` : float <br/>
The order of the differintegral to be computed.<br/>

`f_name` : function handle, lambda function, list, or 1d-array of function values<br/>
This is the function to be differintegrated.<br/>

`domain_start` : float<br/>
The left-endpoint of the function domain. Default value is 0.<br/>

`domain_end` : float<br/>
The right-endpoint of the function domain; the point at which the differintegral is being evaluated. Default value is 1.<br/>

`num_points` : integer<br/>
The number of points in the domain. Default value is 100.<br/>

</ul>

### Examples
```Python
DF_poly = GLpoint(-0.5, lambda x: 3*x**2 - 9*x + 2)
DF_sqrt = GLpoint(0.5, lambda x: np.sqrt(x), 0., 1., 100)
```
Results in `DF_poly = -2.7114999074381636` and `DF_sqrt = 0.8907517465196224`.