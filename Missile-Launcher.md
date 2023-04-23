How to use the MissileLauncher-script:
* Attach the script to whatever game object, add empty game object as children where the missile should spawn.
* Add these empty game object to the hardpoint-list in the script.
* Drag a missile prefab to the script. That prefab needs the Missile-script and that in turn needs some stuff...
* Choose an appropriate reload time (in seconds).

Once that is done you can either aim the launcher towards the target you want or just the seekers of the missiles if it's a fixed launcher. 
To do that check `missileLauncher.HasMissile`, if this is true call: `missileLauncher.SetCageDirection(dir)` . Where `dir` is a `Vector3` in world space, a vector to the target...

You can use `missileLauncher.ReadyToLaunch` to see if there is a target to fire at, then call `missileLauncher.LaunchMissile()`

Make sure the missile used is on autoUncage (auto "lock-on"). Otherwise you have to manually uncage. This should be no issue if the missile is pointing at the target.

` missileLauncher.GetSeekerHead()` can be used to directly manipulate the Seeker, but autoUncage is not exposed atm. (I think?)
