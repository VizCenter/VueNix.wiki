# Merge ParaView Vrui with ParaView-OpenVR plugin

The idea of having multiple applications may not be good for the community adoption. Will have to bring VueNix Vrui implementation and OpenVR implementation together

# Abstracting out VTK Event mechanism

VTK's event system is very ridgid. VTK has done a good job abstracting out the windows so that we can now put VTK rendering into VR. However we will still need to work on abstracting out the inputs such that all the innate interactor styles can be used as well. This can be done by putting a thin layer of code which maps the device inputs to low level vtk inputs. This way we can map analog from gamepads into places where the mouse would be used. Or remap 3d tracked inputs to come from a leap motion instead of the Vive Controllers. This will make VTK more ready for a generalized IO.

# Look into OpenVR API compatibility with CAVE like systems

On OpenVR wiki it says that they will be working with OSVR. If so then there may already be plans of making OpenVR more general for various VR platforms. If this is happens then VR device and interaction mechanism will get more standardized. 

# Connect with Sensei In-situ Backend

Currently Sensei only has a push paradigm. This means that the simulation streams data to the front-end while it is running. However there is no mechanims to send parameters the other way and steer the simulation from the visualization and interaction frontend. Also currently the visualization pipeline has to be premade and hardcoded into the simulation code. It would be interesting to see how we could make this more flexible and have the pipeline get created on the fly. It is another step from steering where we are not just changing parameters but in effect we are changing the code on the simulator at run-time.

# Wrap the client server wrapping in Common Lisp

This is a secret sauce to get some of the magic I want to happen with In-Situ.