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

Let $P(t)$ be location of impact at time $t$, thus $t$ will be the time to impact.

Impact occure when $P_T + v_Tt = P_P + v_Pt$ so we move it all to one side

$$P_T - P_P + v_Tt - v_Pt = 0$$

We let $P_T - P_P = \overline{s}$ and break out $t$

$$\overline{s} + t(v_T - v_P) = 0$$

As our expression currently contain $v_P$ that is unknown we need to do something about that.
Now, there is a formula regarding dot-products that say

$$(\overline{a} + \overline{b}) \cdot (\overline{a} - \overline{b})  = |a|^2 - |b|^2$$

We do have $(v_T - v_P)$ so we could try multipling both sides with $(\overline{s} + t(v_T + v_P))$ to achive the $|v_P|$ we do have!
 
$$(\overline{s} + t(v_T + v_P)) \cdot (\overline{s} + t(v_T - v_P)) = 0 \implies $$

$$\overline{s}  \cdot \overline{s} + t(v_T + v_P) \cdot \overline{s} + t(v_T - v_P) \cdot \overline{s} + t^2(|v_T|^2 - |v_P|^2) = 0 \implies $$

$$\overline{s}  \cdot \overline{s} + t(v_T + v_P + v_T - v_P) \cdot \overline{s} + t^2(|v_T|^2 - |v_P|^2) = 0 $$ 

The last line is just there to illustrate that the unknown term $v_P$ cancels out leving us with a quite pleasant expression

$$\overline{s}  \cdot \overline{s} + 2t(v_T \cdot \overline{s}) + t^2(|v_T|^2 - |v_P|^2) = 0$$

If we now replace some terms

$$a = |v_T|^2-|v_P|^2, \space \space   b= 2(v_T \cdot \overline{s}), \space \space   c = \overline{s}  \cdot \overline{s}$$

We can see a familiar formula, the quadratic formula, take shape

$$at^2 + b t + c = 0 \implies t = {-b \pm \sqrt{b^2-4ac} \over 2a}$$

We now have the discriminant $d = b^2-4ac$ and if  $d < 0$  no impact can occur. The case $d = 0$ is ignored due to floating point inaccuracies causing some unwanted results. This mean a few false negatives and will report no impact on some cases where it could occur, however this is for a game and fast stable results are preferred.

$$p = {-b \over 2a}  \text{ and } q = {\sqrt{d} \over 2a} \implies $$

$$
\begin{cases}
t_1 = p - q \\
t_2 = p + q \\
\end{cases}
$$

$$
t =
\begin{cases}
\text{ if }t_1 > t_2 \text{ and } t_2 > 0 \text{ then } t_2 \\
\text{ else } t_1
\end{cases}
$$

We select the smallest positive $t$ as we want the soonest impact possible, and now as we have $t$ computing the impact point is quite trivial 

$$ P(t) = P_T + v_Tt $$

Note that we still do not have $v_P$, we have to compute that from $P(t)$ and $P_P$. Can be done as follows:

$$v_P = {P(t) - P_P \over |P(t) - P_P| } |v_P| $$

In words, normalize the vector to impact from projectile position and multiply with the projectile speed.

 