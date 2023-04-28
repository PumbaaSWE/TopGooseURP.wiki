TargetingMath is a static class for computing vectors to get better shots on target. Does not take accelerations into account, like gravity or drag.

Following two methods are avilible:
```C#
public static bool ComputeImpact(Vector3 tPos, Vector3 tVel, Vector3 pPos, float pSpeed, out Vector3 location, out float tti)
```

```C#
public static bool ComputeVector(Vector3 tPos, Vector3 tVel, Vector3 pPos, float pSpeed, out Vector3 pVel)
```

Usage:
```C#
Vector3 tPos; // The targets current position, (initial position)
Vector3 tVel; // The targets current velocity, (initial velocity or v0)
Vector3 pPos; // The current position of the projectile (can be bullet spawn location)
float pSpeed; // Speed of the projectile

//returns true if an impact location can be found
if(TargetingMath.ComputeImpact(tPos, tVel, pPos, pSpeed, out Vector3 location, out float tti)){ 
    //location is the Vector3 in world space where impact/collision will occur.
    //tti is Time To Impact in seconds. use _ if not needed
}
```


How does it compute the impact location and time?

We know some details already, lets list them:
$P_T$ is position of the target, $v_T$ is the velocity of the target, $P_P$ is the position of the projectile. We also know the speed of the projectile but not the direction, i.e. we know  $\lvert v_P \rvert$ but not $v_P$, the velocity vector of the projectile.

Let $P(t)$ be location of impact at time $t$, $t$ will be the time to impact.

Impact occure when $P_T + v_Tt = P_P + v_Pt$ so we move it all to one side

$P_T - P_P + v_Tt - v_Pt = 0$

We let $P_T - P_P = \overline{s}$ and break out $t$


$\overline{s} + t(v_T - v_P) = 0 $ 

$(\overline{s} + t(v_T + v_P)) \cdot (\overline{s} + t(v_T - v_P)) = 0 \implies $ 

Now; there is a rule regarding dot-products that say  $(\overline{a} + \overline{b}) \cdot (\overline{a} - \overline{b})  = |a|^2 - |b|^2$ so we use that in our simplification

$(\overline{s}  \cdot \overline{s} + t(v_T + v_P) \cdot \overline{s} + t(v_T - v_P) \cdot \overline{s} + t^2(|v_T|^2 - |v_P|^2)$ 

$(\overline{s}  \cdot \overline{s} + t(v_T + v_P + v_T - v_P) \cdot \overline{s} + t^2(|v_T|^2 - |v_P|^2) = 0$ simplify: $v_P$ cancels out!

$(\overline{s}  \cdot \overline{s} + 2t(v_T \cdot \overline{s}) + t^2(|v_T|^2 - |v_P|^2) = 0$, replace some terms

$a = |v_T|^2-|v_P|^2, \space \space   b= 2(v_T \cdot \overline{s}), \space \space   c = \overline{s}  \cdot \overline{s}$

We can now use the quadratic formula:

$at^2 + b t + c = 0 \implies t = {-b \pm \sqrt{b^2-4ac} \over 2a}$

$$
\begin{multline}
\shoveleft{\text{Discriminant: } d = b^2-4ac, \space d < 0 \implies \text{no impact}}
\end{multline}
$$

$$
\begin{multline}
\shoveleft{
p = {-b \over 2a}, \space q = {\sqrt{d} \over 2a} \implies}
\end{multline}
$$

$$
\begin{multline}
\shoveleft{
\begin{cases}
t_1 = p - q \\
t_2 = p + q \\
\end{cases}}
\end{multline}
$$

$$
\begin{multline}
\shoveleft{
\text{ if }t_1 > t_2 \text{ and } t_2 > 0 \text{ then } t = t_2, \text{ else }  t = t_1}
\end{multline}
$$

 