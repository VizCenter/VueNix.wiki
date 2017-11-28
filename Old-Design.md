<img src="https://github.com/VizCenter/VueNix/wiki/images/VueNixUpdateImages.020.png">

Figure above is the old system which is designed and developed in house. Our main language for the shell is Common Lisp. This is because common lisp gives us the ability to describe code as data and has design-time, debug-time, build-time and run-time all designed into its run-time. It is an extremely dynamic system with ability to write, run, recover from failure etc at run-time. Also since code is data we can easily represent code as graphical components and can also modify and introspect the entire system from the visual GUI.

Inputs to the system can be any dataset coming from simulation-code running on supercomputers, big data-bases, sensors etc.

The distributed database is the base data-store for all the system components. This database will hold all the references to most objects seen in the Graphical interface.The idea is to use systems like couch-db/mongo-db as a base distributed data-store. These objects will be accessible throughout the networked system making the objects ubiquitously accessible.

Distributed OpenCL like SNUCL is going be be the main computational back-end. OpenCL also gives us the flexibility to define and compile compute elements on the fly making it highly compatible with our design. A distributed OpenCL will not only work on parallel CPU/GPU components on a host but also in a cluster. It abstracts the cluster behind the OpenCL API.

We model the nodes as functional agents. Agents are active and independent components which can be connected, disconnected to and from other agents. They are functional components meaning that they execute a given function however they also facilitate pipeline logic for data-flow programming. We will be heavily borrowing from the Foundation of Physical Agents (FIPA) standard to implement this.

The graphical components are going to be standardized X3D components and will serve the various graphical requirements of GUI, data-flow view and the end visualization. The back-end for this will be an OpenGL API which is compatible across desktop and embedded platforms.

The advantage of this design is that everything is controlled and we can expect a well designed and robust system. However almost all components are written from scratch and the development effort is enormous. We are therefore also looking at a 'quick hack' design which could eventually be molded into the currently discussed design.
