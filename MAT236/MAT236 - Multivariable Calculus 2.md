## <u>12: Vectors and the Geometry of Space</u>
### <u>12.1: Three-Dimensional Coordinate System</u>
Points in the two-dimensional plane $\mathbb{R}\times \mathbb{R}=\mathbb{R}^{2}$ are described by ordered pairs of two real numbers, representing the two axes; points in three-dimensional space $\mathbb{R}\times \mathbb{R}\times \mathbb{R}=\mathbb{R}^{3}$ are described by ordered triples of three real numbers, representing the three axes
- Three-dimensional space then contains the three coordinate planes; the $xy$, $xz$, and $yz$ planes, which are divided into eight **octants** by the axes 

Equations in $\mathbb{R}^{3}$ represent **surfaces** rather than **curves**; the simplest of these surfaces are planes defined by a single coordinate; ex. $z=5$ is the set of all ordered triples whose $z$ coordinate is $5$
- For a constant $c$, $x=c$ is a plane parallel to the $yz$-plane, $y=c$ a plane parallel to the $xz$-plane, and $z=c$ a plane parallel to the $xy$-plane
	- Furthermore, if any of the three variables are **not explicit** in an equation, then the surface described by the equation extends infinitely along that axis; that variable essentially has an implicit $0$ coefficient, allowing it to take any value
		- Ex. $y=3x-2$ is a simple linear function in the $xy$-plane, which in $\mathbb{R}^3$ becomes a plane extending infinitely up and down the $z$-axis (and thus cannot be represented as a function of two variables!), or $z=x^2$ which is a parabola in the $xz$-plane but extends infinitely along the $y$-axis in $\mathbb{R}^3$
- Equations of the form $\sqrt{x^2+y^2}=c$ represent **circles** with radius $c$, it follows that forms like $\sqrt{x^2+y^2}\leq c$ represent filled-in circles; similarly equations of the form $x^2+y^2=c$ represent circles with the radius $\sqrt{c}$
	- In $\mathbb{R}^3$ these equations define surfaces that extend up and down the $z$-axis to form **hollow cylinders** with the radii of the relevant circle
	- If we remove the constant and instead treat these like functions in $\mathbb{R}^{3}$, ex. $f(x,y)=\sqrt{ x^2+y^2 }$ and $f(x,y)=x^2+y^2$, the resulting surfaces are a cone and a paraboloid respectively (this will become clear when cross-sections are introduced)

We can easily derive that the **distance** between two points in $\mathbb{R}^{3}$ is $\sqrt{(x_{2}-x_{1})^{2}+(y_{2}-y_{1})^{2}+(z_{2}-z_{1})^{2}}$
- The equation of a **sphere** centered at $(a,b,c)$ with radius $\sqrt{ r }$ now follows as $(x-a)^{2}+(y-b)^{2}+(z-c)^{2}=r$
- Often we have equations of the form $x^{2}+y^{2}+z^{2}+ax+by+cz+d=0$; these actually represent spheres as well, and we can reveal that by grouping terms and **completing the square**:
	- Ex. $x^{2}+y^{2}+z^{2}+4x+6y+2z+6=0$ goes to $(x^{2}+4x+4)+(y^{2}+6y+9)+(z^{2}+2z+1)=-6+4+9+1$ and finally to $(x+2)^{2}+(y+3)^{2}+(z+1)^{2}=8$

Consider that surfaces representing functions in $\mathbb{R}^3$ can have:
- **Any number** of $x$-**intercepts** and $y$-**intercepts**; this includes the possibilities of zero or infinite intercepts as well
- **Zero or one** $z$-**intercepts**; if the function is defined at the origin then the value $f(0,0)$ is the $z$-intercept, otherwise if $f(0,0)$ is not defined then there is no $z$-intercept 
