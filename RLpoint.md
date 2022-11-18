**`differint.RLpoint(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**

Calculate the RL differintegral at a point with the trapezoid rule.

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
RL_sqrt = RLpoint(0.5, lambda x: np.sqrt(x))
RL_poly = RLpoint(0.5, lambda x: x**2 - 4*x - 1, 0., 1., 100)
```
Results in `RL_sqrt = 0.8863462182940769` and `RL_poly = -3.5736673769416707`.