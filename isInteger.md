**`differint.isInteger(n)`**

Given a number, check if it is an integer. Compatible with floats and complex numbers.

<ul>

`n` : float or complex<br/>
Input number. Is considered an integer if the decimal part is 0, and the imaginary part is 0.<br/>

</ul>

### Examples
```Python
>>> isInteger(1)
True
>>> isInteger(1.0)
True
>>> isInteger(1.5)
False
>>> isInteger(1 + 1j)
False
>>> isInteger(1. + 0.j)
True
```