**`differint.RL(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**

Calculate the RL algorithm using a trapezoid rule over an array of function values.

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
RL_sqrt = RL(0.5, lambda x: np.sqrt(x))
RL_poly = RL(0.5, lambda x: x**2 - 4*x - 1, 0., 1., 100)
```
Results in

![image](https://user-images.githubusercontent.com/47254427/202292020-ee6c89ba-e5e8-451e-8d74-61d498f1577b.png)
