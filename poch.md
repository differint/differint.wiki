**`differint.poch(a, n)`**

Returns the Pochhammer symbol $(a)\_{(n)}$. $a$ can be any complex or real number except the negative integers and 0. $n$ can be any nonnegative real. This is also known as the rising factorial. It is defined as $(a)\_{(n)}=\frac{\Gamma(a+n)}{\Gamma(a)}$, or $(a)\_{(n)}=(a)*(a+1)\*...\*(a+n-1)$ if $n$ is a positive integer.

<ul>

`a` : float or complex<br/>
Can be any complex or real number, except the non-positive integers.<br/>

`n` : float<br/>
Can be any real number greater than or equal to zero.<br/>

</ul>

### Examples
```Python
>>> poch(10, 0)
0
>>> poch(10, 1)
10
>>> poch(10, 2)
110
```