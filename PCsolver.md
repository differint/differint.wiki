**`differint.PCsolver(initial_values, alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**

Solve an equation of the form ${}^CD^\alpha[y(x)]=f(x, y(x))$ using the predictor-corrector method, modified to be compatible with fractional derivatives. This method solves the IVP given $y(0) = x_0$, $y^{(k)}(0) = x_k$ for $k = 1, 2, 3,...,\lfloor \alpha \rfloor$. 

<ul>

`initial_values` : list or 1D-array of initial values<br/>
The list of initial values. The number in the i-th index of array should correspond to the value of $y^{(i)}(0)$. Therefore, `len(initial_values)` should be $\lceil \alpha \rceil$.<br/>

`alpha` : float <br/>
The order of the differintegral on the left side of the equation.<br/>

`f_name` : function handle or lambda function<br/>
This is the 2-variable function on the right side of the equation. It should accept 2 variables, first the independent variable, and second the value of the function being solved.<br/>

`domain_start` : float<br/>
The left-endpoint of the function domain. Default value is 0.<br/>

`domain_end` : float<br/>
The right-endpoint of the function domain. Default value is 1.<br/>

`num_points` : integer<br/>
The number of points in the domain. Default value is 100.<br/>

</ul>

### Examples
```Python
>>> y_solved = PCsolver([1, 1], 1.5, lambda x,y : y - x - 1)
>>> theoretical = np.linspace(0, 1, 100) + 1
>>> same = np.allclose(y_solved, theoretical)
```
Results in `same = True`