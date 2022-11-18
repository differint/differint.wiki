**`differint.checkValues(alpha, domain_start, domain_end, num_points)`**

Check each of the inputs to ensure they are valid.

<ul>

`alpha` : float<br/>
Check if alpha is complex, if the method doesn't support it.<br/>

`domain_start` : float<br/>
The lower value of the function to consider. Must be an integer or float.<br/>

`domain_end` : float<br/>
The upper value of the function to consider. Must be an integer or float.<br/>

`num_points` : integer<br/>
The number of points in the range between domain_start and domain_end on which to evaluate the function. Must be an integer.<br/>

`support_complex_alpha` : bool<br/>
If this is `True`, then complex alpha values are supported. If this is `False` and `alpha` is complex, then an error is raised. Default `False`.<br/>

</ul>
