---
Subject: Multiple
Date: 2026-11-17
Purpose: Misc
---

# Further Mathematics

## Coordinate Geometry — Straight Lines

### Sectioning a Line by a Ratio

$\dfrac{m}{n} = \dfrac{x - x_1}{x_2 - x}$

$m$ and $n$ refer to the straight line $AB$ being divided by a point $P$ such that $AP : PB = m : n$. $m$ **does not** refer to the gradient of the line in this case.

$x = \dfrac{mx_2 + nx_1}{m + n}$


$\dfrac{m}{n} = \dfrac{y - y_1}{y_2 - y}$ 

$y = \dfrac{my_2 + ny_1}{m + n}$

External division of a straight line uses the ratio $m : {-n}$.
### Gradient of a Line Segment

$m = \dfrac{\Delta y}{\Delta x} = \dfrac{y_2 - y_1}{x_2 - x_1}$

### Angle of a Slope

$m = \tan \theta$

Given a straight line $y = mx + c$, $\theta$ is the angle the straight line makes with the positive x-axis.

### Angle between Two Lines

$\alpha_2 = \alpha + \alpha_1 \qquad \text{Exterior Angle Theorem}$

Given two lines, $\alpha$ is the angle between the two lines, $\alpha_1$ is the angle between the first line and the positive x-axis, and $\alpha_2$ is the angle between the second line and the positive x-axis.

$\tan(A - B) = \dfrac{\tan A - \tan B}{1 + \tan A \, \tan B}$ 

$\tan \alpha = \dfrac{\tan \alpha_2 - \tan \alpha_1}{1 + \tan \alpha_2 \, \tan \alpha_1} = \dfrac{m_2 - m_1}{1 + m_2 \, m_1}$

$\frac{m_2 - m_1}{1 + m_2 \, m_1}$ gives the tangent of the directed angle from the first line to the second line, which can be  negative. To get the acute angle $\alpha$, take the absolute value of the fraction. If the lines are perpendicular, then $\alpha = 90^\circ$ and the formula is undefined.

### Parallelism and Perpendicularity

For two lines to be parallel, their gradients must be equal to each other, i.e. $m_1 = m_2$.

For two lines to be perpendicular, the product of their gradients must be equal to $-1$. i.e. Their gradients must be negative reciprocals of each other. i.e. $m_1 \, m_2 = -1$, $m_1 = - \frac{1}{m_2}$, or $m_2 = - \frac{1}{m_1}$.

### Equations of a Line

1. **Slope / Gradient Intercept** — $y = mx + c$
2. **One Point Form** — $m(x - x_1) = y - y_1$
3. **Two Point Form** — $\frac{y_2 - y_1}{x_2 - x_1} = \frac{y_2 - y}{x_2 - x} = \frac{y - y_1}{x - x_1}$<br>
	**++Note:++** The equality breaks apart with vertical lines because gradients do not exist on vertical lines. Three points with $x_1 = x_2 = x_3$ are collinear but the gradient test breaks due to division by 0.<br><br>
4. **Perpendicular Distance** — $Q = y \sin \alpha + x \cos \alpha$<br>
	**++Note:++** $Q$ is the perpendicular distance from the origin to the line. $\alpha$ is the angle between the perpendicular from the origin and the positive x-axis.<br><br>
5. **General Form** — $ax + by + c = 0$

## Coordinate Geometry — Points

### Distance between Two Points

$\Delta x = x_2 - x_1$
$\Delta y = y_2 - y_1$

$|AB| = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$

### Area of Three Points 

With Coordinates: $\frac{1}{2} | x_1(y_2 - y_3) + x_2(y_3 - y_1) + x_3(y_1 - y_2) |$ 

With the Determinant:

1. $\dfrac{1}{2} \left| \begin{vmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1\end{vmatrix} \right|$<br><br>


2. $\dfrac{1}{2} \left| x_1 \begin{vmatrix} y_2 & 1 \\ y_3 & 1 \end{vmatrix} - y_1 \begin{vmatrix} x_2 & 1 \\ x_3 & 1 \end{vmatrix} + \begin{vmatrix} x_2 & y_2 \\ x_3 & y_3 \end{vmatrix} \right|$<br>
	**++Note:++** This is the first determinant formula expanded.<br><br>
3. $\dfrac{1}{2} | w_2 z_3 - z_2 w_3 |$<br>
	**++Note:++** $w_2 = x_2 - x_1$, $z_2 = y_2 - y_1$, $w_3 = x_3 - x_1$, and $z_3 = y_3 - y_1$. i.e. $w_n$ is $x_n$ after $x_1$ is shifted  to the origin, and $z_n$ is $y_n$ after $y_1$ is shifted to the origin.

### Collinearity

Three points are collinear if:

1. The area of the "triangle" they make is equal to 0.
	i.e. $\frac{1}{2} | x_1(y_2 - y_3) + x_2(y_3 - y_1) + x_3(y_1 - y_2) | = 0$  
2. If the gradients between any two of the three points are all equal
	i.e. $\frac{y_2 - y_1}{x_2 - x_1} = \frac{y_3 - y_2}{x_3 - x_2} = \frac{y_3 - y_1}{x_3 - x_1}$ 

### Height of a Triangle

$\text{height} = \dfrac{| x_1(y_2 - y_3) + x_2(y_3 - y_1) + x_3(y_1 - y_2) |}{\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}}$

Given triangle $ABC$ and its base is $AB$, therefore its perpendicular height is from $AB$ to $C$.

## Misc.

If $|x| = a$ and $a \geq 0$, then $x = \pm a$.


# Mathematics

## Approximation and Estimation
### Error

$\text{Absolute Error} = | \text{Actual Value} - \text{Measured Value} |$

$\text{Relative Error} = \dfrac{\text{Absolute Error}}{\text{Actual Value}}$

$\text{Relative Error}= \dfrac{| \text{Actual Value} - \text{Measured Value} |}{\text{Actual Value}}$

Relative Error is undefined when Actual Value is equal to 0.

$\text{Percentage Error} = \text{Relative Error} \times 100\%$

$\text{Percentage Error} = \dfrac{\text{Absolute Error}}{\text{Actual Value}} \times 100\%$

$\text{Percentage Error} = \dfrac{| \text{Actual Value} - \text{Measured Value} |}{\text{Actual Value}} \times 100\%$

### Limits of Accuracy

$\text{Limit of Accuracy / Maximum Error} = \pm \dfrac{\text{Unit}}{2}$

Unit refers to the smallest place value the measurement is rounded to. e.g. When rounding to 1 decimal place a "unit" is 0.1, and thus the limit of accuracy is $\frac{0.1}{2} = 0.05$.

$\text{Lower Bound} = \text{Actual Value} - \text{Limit of Accuracy}$

$\text{Upper Bound} = \text{Actual Value} + \text{Limit of Accuracy}$

## Algebraic Identities

$(x + y)^2 = x^2 + 2xy + y^2$
$(x - y)^2 = x^2 - 2xy + y^2$
$(x + y)(x - y) = x^2 - y^2 \qquad \text{(Difference of two squares)}$

$\dfrac{x}{y}$ is undefined when $y = 0$, and when $y \ne 0$ is equal to 0 when $x = 0$.

$\dfrac{a}{b} + \dfrac{c}{d} = \dfrac{ad + bc}{bd}$

$\dfrac{a}{b} - \dfrac{c}{d} = \dfrac{ad - bc}{bd}$

# Physics

## Electrical Energy and Power

$W = QV = IVt = Pt = I^2 Rt = \frac{V^2 t}{R}$
$Q = It$
$V = IR$
$I = \frac{V}{R}$
$P = \frac{W}{t} = IV = I^2R = \frac{V^2}{R}$


$$
\begin{array}{r@{\; \hcline{2em} \;}l@{\quad}l}
W & \text{Electrical Energy} & \text{(Joules, J)}
\\
Q & \text{Electrical Charge} & \text{(Coulombs, C)} 
\\
V & \text{Potential Difference} & \text{(Volts, V)} 
\\
I & \text{Electric Current} & \text{(Amperes, A)}
\\
R & \text{Electrical Resistance} & \text{(Ohms, \( \Omega \))}
\\
P & \text{Electrical Power} & \text{(Watts, W)}
\\
t & \text{Time} & \text{(Seconds, s)} \end{array}
$$ 

### Buying and Selling Electrical Energy

$1\mathrm{kWh} = 3.6\mathrm{MJ} = 3 \, 600 \, 000 \mathrm{J}$ 
$\text{Cost} = Pct$

$$
\begin{array}{r@{\; \hcline{2em} \;}l@{\quad}l}
\text{Cost} & \text{Cost} & \text{(Kobo, kobo)}
\\
P & \text{Electrical Power} & \textbf{(Kilowatts, kW)}
\\
c & \text{Unit Cost of Electrical Energy} & \text{(Kobo per Kilowatt Hour, kobo / kWh)}
\\
t & \text{Time} & \textbf{(Hours, h)} \end{array}
$$ 
## Vector Quantities

### Resultant of Vector Addition

1. **Same Direction** — $R = F_1 + F_2$<br>
	Given resultant force/vector $R$ and forces/vectors $F_1$ and $F_2$.<br><br>
2. **Opposite Directions** — $R = | F_1 - F_2 |$
3. **Perpendicular Directions** — $R = \sqrt{F_1^2 + F_2^2}$
4. **Multiple Vectors** — idk bro resolve the components into x and y, use numbers 1 and 2 on the componented ones and finally do 3.



$\tan \alpha = \frac{y}{x}$


$\begin{array}{r@{\;}c@{\;}l@{\quad}l} R & \hcline{2em} & \text{Resultant Force / Vector} & \text{(Newtons, N)} \\ F_1 & \hcline{2em} & \text{First Force / Vector} & \text{(Newtons, N)} \\ F_2 & \hcline{2em} & \text{Second Force / Vector} & \text{(Newtons, N)} \\ \alpha & \hcline{2em} & \text{Direction of Resultant from the +ve \(x\)-axis} & \text{(Degrees, \(^\circ\))} \\ x & \hcline{2em} & \text{Purely Horizontal Vector / Component} & \text{(Newtons, N)} \\ y & \hcline{2em} & \text{Purely Vertical Vector / Component} & \text{(Newtons, N)} \end{array}$

Units shown are for forces. For other vectors, use that quantity's unit.

### Resolution of Vectors into Components

$x = F\cos \theta$
$y = F\sin \theta$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} F & \hcline{2em} & \text{Force / Vector} & \text{(Newtons, N)} \\ \theta & \hcline{2em} & \text{Angle made with the \(x\)-axis} & \text{(Degrees, \(^\circ\))} \\ x & \hcline{2em} & \text{Horizontal Component} & \text{(Newtons, N)} \\ y & \hcline{2em} & \text{Vertical Component} & \text{(Newtons, N)} \end{array}$


## Motion

$v = u + at$
$s = ut + \frac{1}{2} at^2$
$v^2 = u^2 + 2as$
$s = \frac{1}{2} t(u + v)$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} v & \hcline{2em} & \text{Final Velocity} & \text{(Metres per second, m/s)} \\ u & \hcline{2em} & \text{Initial Velocity} & \text{(Metres per second, m/s)} \\ a & \hcline{2em} & \text{Acceleration} & \text{(Metres per square second, m/s\(^2\))} \\ t & \hcline{2em} & \text{Time} & \text{(Seconds, s)} \\ s & \hcline{2em} & \text{Displacement} & \text{(Metres, m)} \end{array}$

## Projectile in Motion

### Horizontal Launch

$R = x = ut$
$h = y = \frac{1}{2}gt^2$
$H = ut + \frac{1}{2}gt^2$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} R & \hcline{2em} & \text{Range} & \text{(Metres, m)} \\ h & \hcline{2em} & \text{Height} & \text{(Metres, m)} \\ H & \hcline{2em} & \text{Total Distance} & \text{(Metres, m)} \\ u & \hcline{2em} & \text{Initial Velocity} & \text{(Metres per second, m/s)} \\ g & \hcline{2em} & \text{Acceleration due to gravity} & \text{(Metres per square second, m/s\(^2\))} \\ t & \hcline{2em} & \text{Time} & \text{(Seconds, s)} \end{array}$

### Angled/Vertical Launch

$h = \dfrac{u^2 \sin ^2 \theta}{2g}$

$t = \dfrac{u \sin \theta}{g}$

$T = \dfrac{2u \sin \theta}{g}$

$R = \dfrac{u^2 \sin (2 \theta)}{g}$

$R_M = \dfrac{u^2}{g}$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} h & \hcline{2em} & \text{Maximum Height Attained} & \text{(Metres, m)} \\ t & \hcline{2em} & \text{Time Taken to reach Max Height} & \text{(Seconds, s)} \\ T & \hcline{2em} & \text{Time in Flight} & \text{(Seconds, s)} \\ R & \hcline{2em} & \text{Horizontal Range} & \text{(Metres, m)} \\ R_M & \hcline{2em} & \text{Maximum Range} & \text{(Metres, m)} \\ u & \hcline{2em} & \text{Initial Velocity} & \text{(Metres per second, m/s)} \\ \theta & \hcline{2em} & \text{Angle made with the +ve \(x\)-axis} & \text{(Degrees, \(^\circ\))} \\ g & \hcline{2em} & \text{Gravity} & \text{(Metres per square second, m/s\(^2\))} \end{array}$

## Circular Motion / S.H.M.

### Circular Motion

$s = \theta r$

$v = \omega r$

$a_t = \alpha r$ 

$a_c = \dfrac{v^2}{r} = \omega ^2 r$

$F_C = \dfrac{mv^2}{r} = m \omega ^2 r$

$F_F = -\dfrac{mv^2}{r}$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} s & \hcline{2em} & \text{Arc Length} & \text{(Metres, m)} \\ \theta & \hcline{2em} & \text{Angle Swept} & \text{(Radians, rad)} \\ r & \hcline{2em} & \text{Radius} & \text{(Metres, m)} \\ v & \hcline{2em} & \text{Linear Velocity} & \text{(Metres per second, m/s)} \\ \omega & \hcline{2em} & \text{Angular Velocity} & \text{(Radians per second, rad/s)} \\ \alpha & \hcline{2em} & \text{Angular Acceleration} & \text{(Radians per square second, rad/s\(^2\))} \\ a & \hcline{2em} & \text{Linear Acceleration} & \text{(Metres per square second, m/s\(^2\))} \\ m & \hcline{2em} & \text{Mass} & \text{(Kilograms, kg)} \\ F_C & \hcline{2em} & \text{Centripetal Force} & \text{(Newtons, N)} \\ F_F & \hcline{2em} & \text{Centrifugal Force} & \text{(Newtons, N)} \end{array}$

### Period and Frequency

$\omega = 2 \pi f$

$f = \dfrac{\omega}{2 \pi} = \dfrac{1}{T}$

$T = \dfrac{2 \pi}{\omega} = \dfrac{1}{f}$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} \omega & \hcline{2em} & \text{Angular Velocity} & \text{(Radians per second, rad/s)} \\ f & \hcline{2em} & \text{Frequency} & \text{(Hertz, Hz)} \\ T & \hcline{2em} & \text{Period} & \text{(Seconds, s)} \end{array}$

### Simple Harmonic Motion

$y = A \sin \omega t \quad \text{or} \quad A \sin (\omega t + \phi)$

$v = \pm \omega \sqrt{A^2 - y^2}$

$a = -\omega ^2 y$

$v_{\mathrm{max}} = \omega A$

$a_{\mathrm{max}} = \omega ^2 A$

$\mathrm{K.E_{max}} = \frac{1}{2} mv_{\mathrm{max}}^2$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} y & \hcline{2em} & \text{Displacement} & \text{(Metres, m)} \\ A & \hcline{2em} & \text{Amplitude} & \text{(Metres, m)} \\ \omega & \hcline{2em} & \text{Angular Velocity} & \text{(Radians per second, rad/s)} \\ t & \hcline{2em} & \text{Time} & \text{(Seconds, s)} \\ \phi & \hcline{2em} & \text{Phase Angle} & \text{(Radians, rad)} \\ v & \hcline{2em} & \text{Velocity} & \text{(Metres per second, m/s)} \\ v_{\mathrm{max}} & \hcline{2em} & \text{Maximum Velocity} & \text{(Metres per second, m/s)} \\ a & \hcline{2em} & \text{Acceleration} & \text{(Metres per square second, m/s\(^2\))} \\ a_{\mathrm{max}} & \hcline{2em} & \text{Maximum Acceleration} & \text{(Metres per square second, m/s\(^2\))} \\ m & \hcline{2em} & \text{Mass} & \text{(Kilograms, kg)} \\ \mathrm{K.E_{max}} & \hcline{2em} & \text{Maximum Kinetic Energy} & \text{(Joules, J)} \end{array}$

### Hooke's Law

$F \propto e$

$F = Ke$

This is only valid within the elastic limit.

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} F & \hcline{2em} & \text{Restoring Force} & \text{(Newtons, N)} \\ K & \hcline{2em} & \text{Spring Constant} & \text{(Newtons per metre, N/m)} \\ e & \hcline{2em} & \text{Extension} & \text{(Metres, m)} \end{array}$

### Simple Pendulum

$T = 2 \pi \sqrt{\dfrac{l}{g}}$

$f = \dfrac{\sqrt{\frac{g}{l}}}{2 \pi}$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} T & \hcline{2em} & \text{Period} & \text{(Seconds, s)} \\ f & \hcline{2em} & \text{Frequency} & \text{(Hertz, Hz)} \\ l & \hcline{2em} & \text{Length of String} & \text{(Metres, m)} \\ g & \hcline{2em} & \text{Gravity} & \text{(Metres per square second, m/s\(^2\))} \end{array}$

### Spiral Spring

$T = 2 \pi \sqrt{\dfrac{M}{K}}$

$f = \dfrac{\sqrt{\frac{K}{M}}}{2 \pi}$

$\begin{array}{r@{\;}c@{\;}l@{\quad}l} T & \hcline{2em} & \text{Period} & \text{(Seconds, s)} \\ f & \hcline{2em} & \text{Frequency} & \text{(Hertz, Hz)} \\ M & \hcline{2em} & \text{Mass Attached} & \text{(Kilograms, kg)} \\ K & \hcline{2em} & \text{Spring Constant} & \text{(Newtons per metre, N/m)} \end{array}$

# Identities
## Sine and Cosine Rules

Given 3 angles $A$, $B$, and $C$, and 3 sides $a$, $b$, and $c$.

$c^2 = a^2 + b^2 - 2ab\cos C$
$a^2 = b^2 + c^2 - 2bc\cos A$
$b^2 = a^2 + c^2 - 2ac\cos B$

$\dfrac{a}{\sin A} = \dfrac{b}{\sin B} = \dfrac{c}{\sin C}$

## Trigonometry 

$\sin \theta = \cos (90^\circ - \theta)$
$\cos \theta = \sin (90^\circ - \theta)$
$\tan \theta = \frac{\sin \theta}{\cos \theta}$
$\tan \theta = \cot (90^\circ - \theta)$
$\sin ^2 \theta + \cos ^2 \theta = 1$
$\csc ^2 \theta = 1 + \cot ^2 \theta$
$\sec ^2 \theta = 1 + \tan ^2 \theta$