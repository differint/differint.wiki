**`differint.isPositiveInteger(n)`**

Given a number, check if it is an integer that is greater than 0. Compatible with floats and complex numbers.

<ul>

`n` : float or complex<br/>
Input number. Is checked by [isInteger](isInteger) and then compared with 0.<br/>

</ul>

### Examples
```Python
>>> isPositiveInteger(1)
True
>>> isPositiveInteger(1.0)
True
>>> isPositiveInteger(1.5)
False
>>> isPositiveInteger(-2)
False
>>> isPositiveInteger(1. + 0.j)
True
```