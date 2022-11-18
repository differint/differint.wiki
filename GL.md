**`differint.GL(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**



Computes the GL fractional derivative of a function for an entire array of function values.

<ul>

`alpha` : float <br/>
The order of the differintegral to be computed.<br/>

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
DF_poly = GL(-0.5, lambda x: x**2 - 1)
DF_sqrt = GL(0.5, lambda x: np.sqrt(x), 0., 1., 100)
```
Results in
![image](https://user-images.githubusercontent.com/47254427/202290284-9f095889-20c9-4d8c-a933-437bdbafef71.png)

