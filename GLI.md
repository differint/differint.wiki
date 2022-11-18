**`differint.GLI(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**
Computes the 'improved' GL fractional derivative of a function for an entire array of function values. The 'improved' definition uses the 3-point Lagrange interpolation found in:
            
    Oldham, K. & Spanier, J. (1974). The Fractional Calculus: Theory and Applications of Differentiation 
    and Integration to Arbitrary Order. Academic Press, Inc.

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
GLI_poly = GLI(-0.5, lambda x: x**2 - 1)
GLI_sqrt = GLI(0.5, lambda x: np.sqrt(x), 0., 1., 100)
```
Results in
![image](https://user-images.githubusercontent.com/47254427/202291055-35fe21e8-15da-4418-a928-57fea459bed1.png)
