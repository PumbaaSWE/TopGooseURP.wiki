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
