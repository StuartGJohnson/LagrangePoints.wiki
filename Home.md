<p dir="auto"><a href="https://chrome.google.com/webstore/detail/xdoc/anidddebgkllnnnnjfkmjcaallemhjee" rel="nofollow"><img src="https://camo.githubusercontent.com/8d6646d9efd98ffed456b73a3c5503ea3615cf6b59ef45519b9104dbc9f5163c/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f52656e6465726564253230776974682d78646f632d6632656563623f7374796c653d666c61742d737175617265" alt="xdoc" data-canonical-src="https://img.shields.io/badge/Rendered%20with-xdoc-f2eecb?style=flat-square" style="max-width: 100%;"></a></p>

Welcome to the LagrangePoints wiki! The analysis below is the start of a project whose goal is the modeling of spacecraft control in [Simulink](https://www.mathworks.com/products/simulink.html) and [Modelica](https://modelica.org/). All mathematical and theoretical mistakes are to be blamed on the author of this wiki!

References:

This bit of math was inspired by Scott Manley's video on YouTube:

Scott Manley. "What Makes Lagrange Points Special Locations In Space" YouTube, Oct. 15 2021, https://www.youtube.com/watch?v=7PHvDj4TDfM&t=681s.

Also see:

John Baez, "Lagrange Points", Jan. 21 2009, https://math.ucr.edu/home/baez/lagrange.html.

# Forces in a 2-body system in uniform circular motion about the center of mass

A two-body system of masses $`m_0`$ and $`m_1`$ in uniform circular motion in the $`xy`$ plane about their center of mass at $`(0,0)`$ can be described in a co-rotating coordinate system such that

<pre lang="math"><code>
 \vec{r}_0 = (-x_0,0), x_0 > 0 \\
 \vec{r}_1 = (x_1,0), x_1 > 0 \\
</code></pre>

define the positions of the corresponding masses. In this co-rotating coordinate system, each stationary (in uniform circular motion) mass is subject to two forces: the gravitational force $`\vec{f}_g`$ due to all the other masses, and the fictitious centrifugal force $`\vec{f}_c`$ due to the fact that the co-rotating coordinate system is not an inertial reference frame. In particular, our two masses $`m_0`$ and $`m_1`$ must each experience $`0`$ total force:

<pre lang="math"><code>
0 = \vec{f}_c + \vec{f}_g \qquad \qquad (1)
</code></pre>

Since both objects are rotating at constant angular velocity $`\omega`$, equation 1 yields the following for masses $`m_0`$ and $`m_1`$, respectively:
<pre lang="math"><code>
m_0 \omega^2 x_0 = \frac{G m_0 m_1}{\left( x_0 + x_1 \right)^2} \qquad \qquad (2)
</code></pre>
<pre lang="math"><code>
m_1 \omega^2 x_1 = \frac{G m_0 m_1}{\left( x_0 + x_1 \right)^2} \qquad \qquad (3)
</code></pre>

Dividing equation 2 by equation 3 results in the relation between masses $`m_0`$ and $`m_1`$ and their fixed positions in co-rotating space:
<pre lang="math"><code>
\frac{x_0}{x_1} = \frac{m_1}{m_0} \qquad \qquad (4)
</code></pre>

In order to define the Lagrange points, let's consider the force on an infinitesimal mass [Scott Manley, 2021] $`m`$ at position $`\vec{r} = r\hat{r}`$. For $`m`$ in uniform circular motion about the center of mass of $`m_0`$ and $`m_1`$, we have the force equation:

<pre lang="math"><code>
\vec{f} = \vec{f}_c\left(m,r\right) - \vec{f}_g\left(m, m_0, \vec{r}-\vec{r}_0\right) - \vec{f}_g\left(m, m_1, \vec{r}-\vec{r}_1\right) \qquad \qquad (5)
</code></pre>

Note that since this infinitesimal mass $`m`$ is stationary in the co-rotating frame, there are no other fictitious forces acting on it. For example, if $`m`$ had non-zero velocity, it would experience a Coriolis force as well. Also, the fact that $`m`$ is far less than either $`m_0`$ or $`m_1`$ allows us to ignore it's negligible contribution to the spatial configuration of this system of bodies. Finally, we are considering all masses to be point masses; the formulas for $`\vec{f}_g`$ do not hold within the physical extent of the masses (amongst other issues!).

Writing out equation 5 in it's full glory results in:
<pre lang="math"><code>
\vec{f} = m \omega^2 \vec{r} - G m m_0 \frac{\vec{r}-\vec{r}_0}{\left|\vec{r}-\vec{r}_0\right|^3} - G m m_1 \frac{\vec{r}-\vec{r}_1}{\left|\vec{r}-\vec{r}_1\right|^3} \qquad \qquad (6)
</code></pre>

We can use equations 2 and 3 to entirely recast equation 6 in terms of locations in co-rotating space:
<pre lang="math"><code>
\vec{f} = m \omega^2 \vec{r} - m \omega^2 x_1 \left( x_0 + x_1 \right)^2 \frac{\vec{r}-\vec{r}_0}{\left|\vec{r}-\vec{r}_0\right|^3} - m \omega^2 x_0 \left( x_0 + x_1 \right)^2 \frac{\vec{r}-\vec{r}_1}{\left|\vec{r}-\vec{r}_1\right|^3} \qquad \qquad (7)
</code></pre>

Dividing out common non-zero factors yields:
<pre lang="math"><code>
\vec{f}\left(\vec{r}\right) \propto \vec{r} - x_1 \left( x_0 + x_1 \right)^2 \frac{\vec{r}-\vec{r}_0}{\left|\vec{r}-\vec{r}_0\right|^3} - x_0 \left( x_0 + x_1 \right)^2 \frac{\vec{r}-\vec{r}_1}{\left|\vec{r}-\vec{r}_1\right|^3} \qquad \qquad (8)
</code></pre>

Equation 8 also holds in any coordinate system scaled by a constant factor $`\vec{r}' = \vec{r} \gamma`$ - as this factor would scale each of the $`x`$ and $`\vec{r}`$ in the equation and therefore each term. A convenient coordinate system to work in for this case is the normalized coordinate system:
<pre lang="math"><code>
\vec{r}_n = \frac{\vec{r}}{x_0 + x_1}
</code></pre>

It is also convenient to shift this coordinate system so that $`m_0`$ (at $`(-x_0,0)`$ in the center of mass coordinate system) is at the origin:
<pre lang="math"><code>
\vec{r}_n = \frac{\vec{r}+\left(x_0,0\right)}{x_0 + x_1} \qquad \qquad (9)
</code></pre>
which also conveniently places $`m_1`$ at $`\left(1,0\right)`$.

# Lagrange points in a 2-body system in uniform circular motion about the center of mass

Solutions $`\vec{r}`$ of 
<pre lang="math"><code>
\vec{f}\left(\vec{r}\right) = 0 \qquad \qquad (10)
</code></pre>
are the Lagrange points of this 2-body system. Squinting at equation 8 suggests that if 
<pre lang="math"><code>
\left|\vec{r}-\vec{r}_0\right| = \left|\vec{r}-\vec{r}_1\right|
</code></pre>
many terms will cancel out. A little more experimentation reveals that, indeed, if
<pre lang="math"><code>
\left|\vec{r}-\vec{r}_0\right| = \left|\vec{r}-\vec{r}_1\right| = x_0 + x_1
</code></pre>

equation 10 is satisfied. These are two Lagrange points forming an equilateral triangle in $`xy`$ location with $`m_0`$ and $`m_1`$. These  are by convention referred to as $`L_4`$ and $`L_5`$, and are invariant to the mass ratio of $`m_0`$ and $`m_1`$ - although the shape of the forces _near_ $`L_4`$ and $`L_5`$ is heavily influenced by the mass ratio.

A little plotting of $`\log\left(\left|\vec{f}\right|\right)`$ (see figures below) reveals 3 additional Lagrange points along the $`x`$-axis of the co-rotating coordinate system. These 3 solutions lie to either side of $`m_0`$ and $`m_1`$ and another between the two masses. The solution for these Lagrange points are the roots of a fifth-order equation in $`x`$. It is a straightforward matter to use a numerical solver to obtain these 3 Lagrange points. Especially convenient is a solver (such as MATLAB's fzero()) which accepts the root brackets, specifically:

<pre lang="math"><code>
f_x(x) = 0 \, \text{s.t.} \begin{cases}
     x_0 -n (x_0+x_1) < x < x_0 - \epsilon &\text{for $L_3$}\\
     -x_0 + \epsilon < x < x_1 - \epsilon &\text{for $L_1$}\\
     x_1 + \epsilon < x < x_1 + n (x_0+x_1) &\text{for $L_2$}
  \end{cases}
</code></pre>

since $`\vec{f}`$ only has an $`x`$-component when evaluated at points on the $`x`$-axis. Note that the outer root limits have been set using $`n=2`$, or $`\pm 2 (x_0+x_1)`$ in the MATLAB code. It should be sufficient to use $`\pm (x_0+x_1)`$, or $`n=1`$.

The Lagrange point table below shows the result of the root finding for Lagrange points $`L_1`$ - $`L_3`$ and the invariant $`L_4`$ and $`L_5`$ points for a range of mass ratios. The last two two-body systems are fictitious, and meant to show what happens at mass ratios near unity.

Also note that the Sun-Earth and Earth-Moon systems do not exist in isolation, do not quite orbit in a single plane, and are not populated by bodies following circular orbits!

<TABLE id="table"><TR><TD class="columnLabel">system</TD><TD class="columnLabel">m0/m1</TD><TD class="columnLabel">coord</TD><TD class="columnLabel">L1</TD><TD class="columnLabel">L2</TD><TD class="columnLabel">L3</TD><TD class="columnLabel">L4</TD><TD class="columnLabel">L5</TD></TR>
<TR class="highlight"><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="1" onblur="writeValue(this.innerHTML)">Earth-Moon</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="9" onblur="writeValue(this.innerHTML)">81.3</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="17" onblur="writeValue(this.innerHTML)">x</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="25" onblur="writeValue(this.innerHTML)">0.849065</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="33" onblur="writeValue(this.innerHTML)">1.16783</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="41" onblur="writeValue(this.innerHTML)">-0.992912</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="49" onblur="writeValue(this.innerHTML)">0.5</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="57" onblur="writeValue(this.innerHTML)">0.5</div></TD>
</TR><TR class="highlight"><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="2" onblur="writeValue(this.innerHTML)"></div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="10" onblur="writeValue(this.innerHTML)"></div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="18" onblur="writeValue(this.innerHTML)">y</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="26" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="34" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="42" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="50" onblur="writeValue(this.innerHTML)">0.866025</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="58" onblur="writeValue(this.innerHTML)">-0.866025</div></TD>
</TR><TR class="highlight"><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="3" onblur="writeValue(this.innerHTML)">Sun-Earth</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="11" onblur="writeValue(this.innerHTML)">330000</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="19" onblur="writeValue(this.innerHTML)">x</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="27" onblur="writeValue(this.innerHTML)">0.99</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="35" onblur="writeValue(this.innerHTML)">1.01007</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="43" onblur="writeValue(this.innerHTML)">-0.999998</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="51" onblur="writeValue(this.innerHTML)">0.5</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="59" onblur="writeValue(this.innerHTML)">0.5</div></TD>
</TR><TR class="highlight"><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="4" onblur="writeValue(this.innerHTML)"></div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="12" onblur="writeValue(this.innerHTML)"></div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="20" onblur="writeValue(this.innerHTML)">y</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="28" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="36" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="44" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="52" onblur="writeValue(this.innerHTML)">0.866025</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="60" onblur="writeValue(this.innerHTML)">-0.866025</div></TD>
</TR><TR class="highlight"><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="5" onblur="writeValue(this.innerHTML)">m0-m1</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="13" onblur="writeValue(this.innerHTML)">5</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="21" onblur="writeValue(this.innerHTML)">x</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="29" onblur="writeValue(this.innerHTML)">0.658556</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="37" onblur="writeValue(this.innerHTML)">1.43808</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="45" onblur="writeValue(this.innerHTML)">-0.902498</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="53" onblur="writeValue(this.innerHTML)">0.5</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="61" onblur="writeValue(this.innerHTML)">0.5</div></TD>
</TR><TR class="highlight"><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="6" onblur="writeValue(this.innerHTML)"></div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="14" onblur="writeValue(this.innerHTML)"></div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="22" onblur="writeValue(this.innerHTML)">y</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="30" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="38" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="46" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="54" onblur="writeValue(this.innerHTML)">0.866025</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="62" onblur="writeValue(this.innerHTML)">-0.866025</div></TD>
</TR><TR class="highlight"><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="7" onblur="writeValue(this.innerHTML)">m0-m1</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="15" onblur="writeValue(this.innerHTML)">1</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="23" onblur="writeValue(this.innerHTML)">x</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="31" onblur="writeValue(this.innerHTML)">0.5</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="39" onblur="writeValue(this.innerHTML)">1.69841</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="47" onblur="writeValue(this.innerHTML)">-0.698406</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="55" onblur="writeValue(this.innerHTML)">0.5</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="63" onblur="writeValue(this.innerHTML)">0.5</div></TD>
</TR><TR class="highlight"><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="8" onblur="writeValue(this.innerHTML)"></div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="16" onblur="writeValue(this.innerHTML)"></div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="24" onblur="writeValue(this.innerHTML)">y</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="32" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="40" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="48" onblur="writeValue(this.innerHTML)">0</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="56" onblur="writeValue(this.innerHTML)">0.866025</div></TD><TD class="data highlight" onclick="writeIndex(this.parentNode.rowIndex)"><div contenteditable="false" tabindex="64" onblur="writeValue(this.innerHTML)">-0.866025</div></TD>
</TR></TABLE>

These 4 systems (with a zoom on the Sun-Earth system near the earth) are shown in the plots of force magnitude and force zero solutions from the table.

![Earth-Moon](https://github.com/StuartGJohnson/LagrangePoints/blob/master/Earth-Moon.png)

![Sun-Earth](https://github.com/StuartGJohnson/LagrangePoints/blob/master/Sun-Earth.png)

![Sun-Earth zoom](https://github.com/StuartGJohnson/LagrangePoints/blob/master/Sun-Earth_zoom.png)

![Fictitious 1](https://github.com/StuartGJohnson/LagrangePoints/blob/master/m0-m1_mr5.png)

![Fictitious 2](https://github.com/StuartGJohnson/LagrangePoints/blob/master/m0-m1_mr1.png)


