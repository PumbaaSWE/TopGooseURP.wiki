# Simple Flight Model

### Introduction

Simple Flight Model for games, here implemented in Unity but applicable to other game engines as well.

Since this is a simplified flight model some real world elements will be ignored and/or assumed to be a certain value. If you want a perfectly realistic model this is not it. Other simplified models also exist. The balance of realism, performance and game feel needs to be balanced and that is up to the game maker to find.

### Wordlist:

* Pitch: The angle of the aircraft around its right axis, often the x component.
* Yaw: The angle of the aircraft around its up axis, often the y component.
* Roll: The angle of the aircraft around its forward axis, often the z component.
* AoA - Angle of Attack: the angle of the airflow in relation to the forward direction of the aircraft. Normally the AoA is referring to the pitch angle, but there exists for yaw as well.
* Mach Number: Ignored in this implementation, google it if interested.
* Reynolds number: Ignored in this implementation, google it if interested.
* Torque: Rotational force.
* Quaternion: Some black magic bullshit.
* Airfoil: The wing kinda, it's shape. 

### Setup

In Unity we will represent the aircraft with a rigidbody, a cool mesh to see it and with a fitting collider. Then we’ll add some scripts.

Anyway: When flying there are 4 forces acting on the airframe; thrust, lift, gravity and drag. But before we compute them we need some information about the aircrafts state, like velocity and angle of attack. 

### Computing the state of the aircraft:
First we compute the velocities, linear and angular, in local space, i.e. in relation to the aircraft. We do this by computing the Quaternion inverse of the aircraft rotation then simply multiplying the velocity and angular velocity of the rigidbody.

Then to compute the angle of attack we do some simple trigonometry on the local velocity using the atan2 call available in most math libraries. 

## The four forces

### Thrust
Is produced by the engine and pushes the aircraft forward, perhaps the most simple to implement. We want some control over how much thrust so we will have a throttle input to modify the thrust. This will be a normalized value between 0 and 1, set by the pilot, and multiplied with a max thrust variable set in the game engine. We’ll say max thrust is in newton even though game engines do not always specify SI units they often have the same relations.

### Lift
Is a force perpendicular to the airflow, and depends on the size of the wing. Oftentimes a lift coefficient is used to quantify this and used in a formula to compute the lift force. The coefficient is not really a constant and is based on multiple factors. In this simplified model it will only depend on the angle of attack as it can easily be described with a curve and is easy to tweak.

The formula for lift using a lift coefficient looks like this:

$$ L = { {1 \over 2} v^2 \rho S C_L} $$

where

* $L$ is the lift force
* $\rho$ is the air density
* $v$ is the velocity
* $S$ is the planform (projected) wing area
* $C_L$ is the lift coefficient at the desired angle of attack (, Mach number, and Reynolds number)

As mentioned before $C_L$ will only depend on angle of attack. To make the model even simpler we will also ignore air density and the planform wing area, these will be bundled together with the constant 12, into a variable called lift power for easier tweaking in the game engine.

Lift velocity: In order to get a more accurate lift vector the velocity used in the formula must be adjusted slightly from the actual velocity of the aircraft in case the wing is not facing the flow direction properly, i.e. a plain going sideways do not get much lift. To do this we project the local velocity on a plane with the normal of the wing's right vector. Swept wings will for example also get less lift as their leading edge is not straight towards the airflow and thus cosine of their sweepyness is used. Makes more sense in code…

### Drag
Is, in contrast to lift, parallel with the airflow and also includes a coefficient and many variables we will ignore and bundle as a drag power variable. We will also include a soft speed limit here that will help determine this coefficient to limit our aircraft to a speed at level flight. 

First the basic drag equation:

$$ F_d = { {1 \over 2} v^2 \rho A C_d} $$

where
* $F_d$ is the drag force
* $\rho$ is the mass density of the fluid
* $v$ is the relative flow velocity
* $A$ is reference area
* $C_d$ is drag coefficient

The mass density and reference area will be bundled into a three dimensional vector to represent the aircraft from three angles. Going forward, sideways, and up or down. This simulates the fact that there is much lower drag when an aircraft is going in the intended direction and we can blend between them for a drag that feels realistic without computing the actual area of the airframe.

To limit the speed a coefficient needs to be computed to limit the speed and will be done assuming the speed limit is the terminal velocity and compute the coefficient from that.

Equation for terminal velocity is:

$$ v_t = \sqrt{ 2 m a \over \rho A C_d} $$

where
* $v_t$ is terminal velocity
* $m$ is mass in kg
* $a$ is acceleration in $m/s^2$
* $\rho$ is the mass density of the fluid
* $A$ is reference area
* $C_d$ is drag coefficient

As mentioned before $\rho A$ is bundled together in a drag power vector and if we keep the forward drag as one and the others as multiples of that we can assume it’s one. 
$v_t$ is known as our soft speed limit, mass of the aircraft is also known.
We do not know acceleration, only the max thrust in newtons.

Interestingly enough this makes the computations easier because:

$$ F = m a  \implies a = {F \over m} $$

where 
* $F$ is max thrust
* $m$ is mass
* $a$ is acceleration

So we get the following:

$$ v_t = \sqrt{ {2 m {F \over m} \over C_d} } $$

Mass will cancel and thus we can break out the $C_d$ as the coefficient we want to have a certain max speed at level flight going straight forward:

$$ v_t = \sqrt{ {2 F \over C_d} } \implies $$

$$ v_t^2 =  {2 F \over C_d}  \implies $$

$$ v_t^2 C_d =  2 F \implies$$

$$ C_d =  {2 F \over v_t^2} $$

Remembering that our drag equation includes a ${1 \over 2}$ we can drop that and the $2$ in our formula for computing the drag coefficient. as they'll cancel out anyway, leaving us with the final formula for drag coefficient:

$$ C_d =  {F \over v_t^2} $$

Computing $C_d$ will only be done once at start. Or in case max thrust is changed for some reason.

We are not done with drag yet as angular drag also exists, this will be done in two steps. The first is the most important to not spin out of control, the second is a choice of the developer if they want it, we’ll take that later. 

First angular drag is perpendicular to rotational direction of the aircraft, like with the normal drag we’ll use a three dimensional vector to be able to have different drag if the aircraft is pitching, yawing or rolling.

To compute rotational force, properly called torque, we need to do a lot of simplifications as it is related to frictional force of the surfaces and other crap we’ll just ignore all of that and use a very simplified model base only on our angular drag power vector and the rotational speed of the aircraft. 

$$F_{av} = \lvert a_v \lvert ^2 *- \hat{ a }_v $$

where
$a_v$ is the local angular velocity of the body and $\hat{a_v}$ is the same but normalized.
The resulting vector $F_{av}$ is then blended with the angular drag power vector with element wise multiplication and applied to the rigidbody as rotational acceleration.

The second part of angular drag, if one wishes, is the fact that certain parts of the aircraft are less “draggy” than others making it point in a certain direction when falling. 
In this implementation we make it point in the forward direction of travel, like a dart.
We apply a torque relative to the velocity modified with a variable to adjust the strength of this force as we still want the ability to turn.


### Gravity
More of an acceleration than a force, applied downwards in this implementation and handled by Unitys rigidbody component.

## What did we miss?

That is all the forces done, there still is the lack of steering and the game loop with related issues.

### Steering
The control input by the player will be a three dimensional vector with each element representing the three axes of rotation, pitch, yaw and roll, in that order. 

To modulate the power based on the velocity of the aircraft we have a curve. Very high or very low speeds may lower the turning speed of the aircraft. 

We’ll also have a fixed three dimensional vector determining the turn speeds on each axis, maybe a fast roll but slow yaw or anything you want. The resulting vector will apply rotational velocity directly to the rigidbody. 

We do this because applying forces around the rigidbody depending on where the steering surfaces are located is much harder to get stable and requires more computations, this model aims to be simple. We can now also focus on other stuff rather than correctly placing airfoils and other doodads. 

### Game loop

All calls are done in fixed update as we deal with physics. A delta time is used where appropriate in case we decide to run on different tick rate. There is some issues with this flight model and the fact that the delta time might be large and that will cause jittery movement as forces oscillate. One frames state might cause more lift, that will change the AoA that next frame will decrease lift, again changing AoA that in tur again increase lift. Can be tuned pretty well with all variables in place but woth noting as it will not fit every game. 

### Setting correct values

Setting a low speed limit and high max thrust will result in high drag coefficient, that in tutn will lower dive speed and make speed variance much smaller. Generally keeping the thrust to weight ratio below 1 is a good idea. Will also result in stalls which are realistic and fun when in the right spot. 

Some drag values cause extreme occilation as mentioned, but some values have been known to compleatly break the game, fixes have been made and we cannot replicate the results so hopefully this is fixed.

