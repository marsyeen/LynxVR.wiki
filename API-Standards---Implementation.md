# The LynxVR APIs can be used in 3 different ways
* Standalone Mode (Device OSC / WS -> Host Game) **NO PC REQUIRED! AWOO!** 
* Client Mode (Device-> Middleware WS Server -> Host Game) **CUSTOM HOOKS WILL GO HERE**
* Desktop Mode (Device-> LynxVR Desktop App (Translator) -> Host Game) **USED FOR MOST INCOMPATIBLE DEVICES**

## Standalone Mode
The standalone mode is currently only being used as ___OSC for VRchat___ but can be implemented for other games.

Once the Standalone OSC Client is connected it will send the following data to theses addresses<br />
``/avatar/parameters/lynxhr_hr1_i`` (Integer) :<br />
``/avatar/parameters/lynxhr_hr2_u`` (Unsigned Float) :<br />
``/avatar/parameters/lynxhr_hr3_s`` (Signed Float) :<br />
``/avatar/parameters/lynxhr_bat`` (Float) :<br />
``/avatar/parameters/lynxhr_bat_charging``(Boolean) :<br />
