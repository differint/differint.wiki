**`differint.CaputoL2point(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**

**Currently only available on experimental fork**

Calculate the Caputo derivative of a function at a point using the L2 method. A note: this method requires evaluation of the point f(domain_end + step size), and currently will only work if `f_name` is a callable function.

    Karniadakis, G.E.. (2019). Handbook of Fractional Calculus with Applications
    Volume 3: Numerical Methods. De Gruyter.

<ul>

`alpha` : float <br/>
The order of the differintegral to be computed. Must be between 1 and 2.<br/>

`f_name` : function handle or lambda function<br/>
This is the function to be differintegrated.<br/>

`domain_start` : float<br/>
The left-endpoint of the function domain. Default value is 0.<br/>

`domain_end` : float<br/>
The right-endpoint of the function domain. Default value is 1.<br/>

`num_points` : integer<br/>
The number of points in the domain. Default value is 100.<br/>

</ul>