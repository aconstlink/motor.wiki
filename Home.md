Welcome to the motor wiki!


motor is the successor of natus. I have been developing natus for a while now and it itself is the successor of prior engines. Still, natus incorporates ideas I would like to change in this engine which are so fundamental to the engine, it needs to be rewritten.

# Basics
- Cmake install tree 
- github workflow 
- better CI with automatic releases

# Core System
- A core system not only in terms of namespaces
- A memory management system starting at the very basis of the engine
- Explicit raw pointer system with ref tracking in the manager + goodies


# Graphics System
- natus shading language -> motor shading language
- the msl then needs to be passable to the graphics system, so the shader can be compiled for the specific rendering backend there
- make the rendering backend exchangeable during runtime (requires window system changes)
- the ogl wrappers need to be implemented within the graphics library

# Window System
- Being able to create windows outside of the app ctor
- Per window initialization in the app
- runtime rendering backend exchange requires to restart/recreate the current window displayed
- runtime rendering backend exchange requires user push notification to inform about exchange

# Performance/Stability
- Fix the micro stuttering problem which is observable when rendering.

# Windows Specific
- Implement XAudio2 backend
- Drop Windows 7/8 development support

# Platform
- XBox target