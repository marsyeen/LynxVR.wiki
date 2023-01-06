# The LynxVR APIs can be used in 3 different ways
* Standalone Mode (Device OSC / WS -> Host Game) **NO PC REQUIRED! AWOO!** 
* Client Mode (Device-> Middleware WS Server -> Host Game) **CUSTOM HOOKS WILL GO HERE**
* Desktop Mode (Device-> LynxVR Desktop App (Translator) -> Host Game) **USED FOR MOST INCOMPATIBLE DEVICES**

## Standalone Mode
The standalone mode is currently only being used as ___OSC for VRchat___ or ___WebSocket for NeosVR___ but can be implemented for other games.

**VRCHAT IMPLEMENTATION**<br />
Once the Standalone OSC Client is connected it will send the following data to theses addresses<br />
<br />
``/avatar/parameters/lynxhr_hr1_i`` (Integer) :<br />
``/avatar/parameters/lynxhr_hr2_u`` (Unsigned Float) :<br />
``/avatar/parameters/lynxhr_hr3_s`` (Signed Float) :<br />
``/avatar/parameters/lynxhr_bat`` (Float) :<br />
``/avatar/parameters/lynxhr_bat_charging``(Boolean) :<br />
``/avatar/parameters/lynxhr_slvl``(Float) :<br />

**NEOSVR IMPLEMENTATION**<br />
*⚠️ This feature is currently unavailable and is **will be available soon***<br />
*⚠️ This method recommends setting up your watch with a hostname or Static IP in your router*<br />
<br />
Example Data Received in NeosVR : ``255,1,1,100,0,50.00`` or ``255,1,1,100,false,50.00``

Let's analyze this, LynxVR uses comma seperated values to send data into the game. Each data variables will be at the same position to keep backwards compatibility and prevent breaking changes.

``hr1 (Integer) , hr2 (Unsigned Float)  ,  hr3 (Signed Float),  bat (Float), bat_charging (Boolean), Stress Level (Float)```

We can also use **Cloud Variables** but this is not officially supported by LynxVR

## Client Mode
*⚠️ As the NeosVR Implementation cannot be used with Server Mode or Standalone yet we're currently using Client Mode, **Standalone will be available soon for NeosVR***<br />
*🔒 Unlock the full potential of LynxVR using any custom apps like OBS, Unreal Engine or Third Party Applications using LynxVR*

**CUSTOM IMPLEMENTATION**<br />
Custom Implementations can be created on the watch by adding a custom port for your application or service, **please note: You cannot add multiple port for the client mode to connect to multiple apps at once, for example OBS and Unreal Engine Game**. this will come at a later date. 

By default we use port **9554** for custom implementations as NeosVR is being used on port **9555** (This can be changed)

Data Structure : <br />
``hr1 (Integer) , hr2 (Unsigned Float)  ,  hr3 (Signed Float),  bat (Float), bat_charging (Boolean), Stress Level (Float)```

## Desktop Mode 
*📢 Most Devices will use this method for connecting to LynxVR, this is due to all the different protocols and us wanting to make a standard.*
If for any reason we cannot develop an app for the device to support LynxVR we'll use other ways of connecting to your device such as **Bluetooth, Third Party Apps or Custom Firmwares**

The watch will connect to the computer running LynxVR Application on their computer. Once connected the application will send a **Mixed Dataset at the same time**<br/><br/>
``/avatar/parameters/lynxhr_hr1_i`` (Integer) :<br />
``/avatar/parameters/lynxhr_hr2_u`` (Unsigned Float) :<br />
``/avatar/parameters/lynxhr_hr3_s`` (Signed Float) :<br />
``/avatar/parameters/lynxhr_bat`` (Float) :<br />
``/avatar/parameters/lynxhr_bat_charging``(Boolean) :<br />
``/avatar/parameters/lynxhr_slvl``(Float) :<br />

and 

``hr1 (Integer) , hr2 (Unsigned Float)  ,  hr3 (Signed Float),  bat (Float), bat_charging (Boolean), Stress Level (Float)``

**⚠️ The API will only send Data will only be received once HR Changes or Battery Info Changes**

***STANDARDS ARE IMPORTANT, STANDARDS ARE IMPORTANT, STANDARDS ARE IMPORTANT, STANDARDS ARE IMPORTANT, STANDARDS ARE IMPORTANT!***