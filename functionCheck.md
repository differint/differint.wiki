**`differint.functionCheck(f_name, domain_start, domain_end, num_points)`**

Check if a function is callable and assign function values. Basically converts python callable functions into lists of values defined on the equispaced grid calculated from domain_start, domain_end, and num_points.

<ul>

`f_name` : function handle, lambda function, list, or 1d-array<br/>
The function or list of values to check.<br/>

`domain_start` : float<br/>
The lower value of the function to consider.<br/>

`domain_end` : float<br/>
The upper value of the function to consider.<br/>

`num_points` : integer<br/>
The number of points in the range between domain_start and domain_end on which to evaluate the function.<br/>

</ul>
