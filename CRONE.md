**`differint.CRONE(alpha, f_name)`**

Calculates the GL derivative approximation using the CRONE operator, for the purpose of edge detection as described in the paper:
            
    Mathieu, B., Melchior, P., Oustaloup, A., and Ceyral, Ch. (2003). Fractional differentiation for edge 
    detection. Signal Processing, 83, pp. 2421 -- 2432.

<ul>

`alpha` : float <br/>
The order of the differintegral to be computed. Any value supported by the [GL](GL) method is supported here.<br/>

`f_name` : list or 1d-array of function values<br/>
This is the function to be differintegrated.<br/>

</ul>

### Examples
```Python
xs = np.arange(0, 1, 0.01)
sqrt = lambda x: np.sqrt(x)
poly = lambda x: x**2 - 4*x - 1
CRONE_sqrt = di.CRONE(0.5, sqrt(xs))
CRONE_poly = di.CRONE(0.5, poly(xs))
```
Results in

![image](https://user-images.githubusercontent.com/47254427/202792761-d0f3165a-1ab7-45c4-b677-69c2d8b0ec5c.png)
