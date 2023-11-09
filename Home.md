Welcome to the motor wiki!


motor is the successor of natus. I have been developing natus for a while now and it itself is the successor of prior engines. Still, natus incorporates ideas I would like to change in this engine which are so fundamental to the engine, it needs to be rewritten.

# Basics
- extension-less header files
- Cmake install tree 
- github workflow 
- better CI with automatic releases

# Core System
- A core system not only in terms of namespaces
- A memory management system starting at the very basis of the engine
- (1) Raw pointer system with ownership tracking in the manager
- (2) handle based resource system, aka std smart pointers
-> basically boils down to an implicit vs explicit system

# Graphics System
- natus shading language -> motor shading language
- the msl then needs to be passable to the graphics system, so the shader can be compiled for the specific rendering backend there
- make the rendering backend exchangeable during runtime (requires window system changes)

# Window System
- Being able to create windows outside of the app ctor
- Per window initialization in the app
- runtime rendering backend exchange requires to restart/recreate the current window displayed
- runtime rendering backend exchange requires user push notification to inform about exchange

# Performance/Stability
- Fix the micro stuttering problem.

# Windows Specific
- Implement XAudio2 backend
- Drop Windows 7/8 development support

# Platform
- XBox target