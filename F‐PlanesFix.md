This plugin attempts to fix multiple bugs that are present with planes and introduces couple of new useful features as well.

# Fixes

## 1. Alpha-Test Reference Fix
Forces the correct alpha-test reference for planes, helis, trains and boats when the game would otherwise use the stock entity value.  
No model changes required. The issue was that by default the textures with alpha looked bad.

## 2. Ground Rolling Wheels + Stationary Hubs
Wheels roll on the ground while hubs stay stationary (typical aircraft behavior).  
Driven by the existing wheel nodes; no extra naming required beyond normal plane hierarchy.

By default the wheels just slid across the ground.

Added also the `hub_rf`, `hub_lf`, `hub_rb`, `hub_lb` features from ImVehFt.

## 3. Bonnet / Boot Openings
Allows planes to open the bonnet and boot via the normal door system, just like cars. By default this option was removed for planes.

Use `bonnet_dummy` and `boot_dummy` as you normally would.

## 4. Plane Lights
Stock vehicle light coronas + automatic lamp texture swap (`vehiclelights` → lit version) based on the usual color markers.

Works with the normal light dummies. Zero dummies are parked so the stock function still runs safely.

By default this option was removed for planes.

## 5. Boat Lights
Just like planes, this feature was removed for boats as well. Now it works for boats as well.

Works on the usual boat model IDs and any vehicle typed as a boat.  
Lamp bits are calibrated once at runtime.

# New features

## 1. Extra Ailerons
Adds a second pair of ailerons that follow the stock ones. Uses same logic as the original aileron.

Required frames:
- `aileron_l2`
- `aileron_r2`
- `aileron2_pos` (hinge point)

The extra ailerons copy the orientation delta of the stock ailerons around the hinge.

## 2. Second Rudder
Adds an extra rudder that follows the stock rudder. Uses the same logic as the original rudder.

Required frames:
- `rudder2`
- `rudder2_pos` (hinge point)


## 3. Custom Exhaust
Startup puff + continuous heat haze on the exhaust dummy.

- Uses dummy slot 6 (exhaust).
- Supports double exhaust (`m_bDoubleExhaust` / model flag).
- No model changes beyond a normal exhaust dummy.
- Also works for helicopters.

Planes are driven from PreRender; helis use a pool walk.

## 4. Landing Gear Doors
Animates landing-gear doors.  

`landing_lf_dummy`, `landing_rf_dummy`, `landing_lr_dummy`, `landing_rr_dummy`

## 5. Improved Hydra Features
Custom features created for Hydra.
### 5.1. Hydra Thruster Offsets
Now possible to change the thruster positions to where ever you need. By default this was hardcoded. 

`thruster_f` and `thruster_r`

To properly set up the position, turn the thrusters downwards in 3ds Max, link the thrusters to them, rotate thrusters back to 0 and link the thruster dummies back to root.

### 5.2. Hydra Afterburner
Adds afterburner effect on the Hydra.  
Automatically cleaned up when the vehicle is destroyed.

Does not require any special effects or textures to be installed, uses game´s own assets.

### 5.3. Hydra Missiles
Missile logic for the Hydra:
- Unguided: fired in pairs
- Homing: sequence 1/6/2/5/3/4

Required nodes: `missile1`, `missile2`, `missile3`, `missile4`, `missile5`, `missile6`


## Notes
- Aileron, rudder and hub caches reset automatically if the vehicle’s clump changes (model swap).
- Exhaust puff matrices use a 32-slot ring.
- All cleanup happens on vehicle destruction.