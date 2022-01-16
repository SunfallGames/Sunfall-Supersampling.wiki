## Camera Stacking in Supersampling 2022

Sunfall Supersampling now supports camera stacking on both **Built-in Pipeline** and **Universal Pipeline**.

**Note: HDRP Compositor is currently not supported officially supported but some users have managed to make it work with certain setups. The official support is currently under research.**

### Camera Stacking on Built-In Pipeline
In order to make use of camera stacking for built-in pipeline, just add the super sampling to the cameras you want to supersample and you are good to go!

Supported stacking setups:
|SSAA Base Camera + SSAA Top Camera|✅|
|SSAA Base Camera + Regular Top Camera|✅|
|Regular Base Camera + SSAA Top Camera|✅|
