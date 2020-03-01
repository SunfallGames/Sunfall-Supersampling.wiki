Coming in 2.1.0 - Spring 2020
------------------
- **New Feature** - Support for URP 7.2.0+ camera stacking feature
- **New Feature** - Support for rendering at fixed resolutions
- **New Feature** - Support for temporal SSAA on Standard Pipeline
- **New Feature** - Support for switching between non-vr and vr at runtime
- **New Feature** - Support for VR SinglePass Instanced rendering
- API improvements
- Runtime improvements

Long term plans
------------------
- Support for SSAA output dithering
- Support for camera stacking on HDRP
- Support for automatic setup on UniversalRP (when pipeline API allows it)
- Downsampling filters on VR with LWRP/UniversalRP 
- Downsampling filters on VR with HDRP

Known issues
------------------
### HDRP
- SSAA breaks overlapping camera support 
- VR support is limited under HDRP at the moment

### LWRP / Universal RP
- There is no way to automatically set up a custom renderer to the LWRP/URP camera Instead it has to be manually selected in the camera inspector after adding the SSAA component.
- VR support is limited under LWRP/URP at the moment

### General
- Temporal SuperSampling is not available under Built-In Pipeline at the moment

