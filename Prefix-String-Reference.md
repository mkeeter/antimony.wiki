
####Binary (takes 2 inputs) F-Rep Operators 
<table>
<tr>
<td align="center">+</td>
<td>addition</td>
</tr>
<tr>
<td align="center">-</td>
<td>subtraction</td>
</tr>
<tr>
<td align="center">*</td>
<td>multiplication</td>
</tr>
<tr>
<td align="center">/</td>
<td>division</td>
</tr>
<tr>
<td align="center">i</td>
<td>minimum</td>
</tr>
<tr>
<td align="center">a</td>
<td>maximum</td>
</tr>
<tr>
<td align="center">p</td>
<td>power</td>
</tr>
</table>

####Unary (single input) F-Rep Operators

<table>
<tr>
<td align="center">s</td>
<td>sine</td>
</tr>
<tr>
<td align="center">c</td>
<td>cosine</td>
</tr>
<tr>
<td align="center">t</td>
<td>tangent</td>
</tr>
<tr>
<td align="center">S</td>
<td>arcsine</td>
</tr>
<tr>
<td align="center">C</td>
<td>arccosine</td>
</tr>
<tr>
<td align="center">T</td>
<td>arctangent</td>
</tr>
<tr>
<td align="center">b</td>
<td>absolute value</td>
</tr>
<tr>
<td align="center">q</td>
<td>square</td>
</tr>
<tr>
<td align="center">r</td>
<td>root</td>
</tr>
<tr>
<td align="center">n</td>
<td>negation</td>
</tr>
</table>

NB: trigonometric operators assume radians

The f-rep syntax accepts four distinct types of atoms. `X`, `Y`, and `Z` are replaced by position in the world’s coordinate system at any given evaluation point. Floating point constants are preceded by `f`, followed by the value (e.g. `f3.14159` or `f6.023e2`3).
For example, a circle (_x² + y² − 1_) is written as `-+qXqYf1`.

Finally, the map operation allows for coordinate transforms to be represented in a
space-efficient manner. The map operator is written as `m` followed by four arguments.
The first three arguments represent transformed expressions _xʹ_, _yʹ_, and _zʹ_ respectively
(in terms of _x_, _y_, and _z_); if a coordinate is not modified then a space appears instead.
The last argument is the expression to evaluate with the transformed coordinates.
The example `m+XYX X` applies the coordinate transform _x’=x+y, y’=x, z’=z_ to the
expression _x_, producing _x+y_ (note that the _z_ coordinate is not modified, because the
third argument following m is a space).