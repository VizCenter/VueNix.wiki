# Requirements divided into 3 categories/goals of VueNix


## Work in VR

* Our first goal is to work in VR. We want a workspace where scientific visualization work can be done. Users should have access to a workspace environment where scientific work can be done various things should be created within the immersive environment. 

* The work that users will be doing is basically making scientific visualization pipelines or do data flow programming. Data flow programming will have a connected list of functions which start with a data source which will be connected to a chain of other functions. The consequent connected functions will take one or more such data sources and return another data-set which can link to other functions downstream. The flow will eventually end up in a sink. The sink is typically some visualization of the data but it could be an output to the network or into a file or database.

*  A node describes the basic unit of work that can be done on a computer system. It takes input and provides an output. Source nodes only give output and sink nodes only accept input.

* Both the visualization pipeline and the rendering of the data are seen in the Virtual Environment simultaneously. 

* In the workspace users could grab and connection different floating nodes (functions) in space and view the output in the same space as the result of constructing this visual program. 

* Users could spend their time writing visual programs for various tasks enabling more usage and evolving the use and perception of the facility to that of collaborative and creative “Work Area”. 

* The work is essentially a data flow pipeline beginning at some type of data-node - linked with diverging connections of function-nodes which eventually end at a visualization-nodes which show the rendered data in some type of visual format.

* This in essence is a dataflowprogramming language. A language describes the  means of defining these basic units of work. The language that is typically used in scientific visualization workflows is a dataflow programming language Eg: Simulink, LabView etc. A Dataflow Programming Language starts with a data source.
The source can be connected to other algorithms (nodes) which process (filters/transforms) the data into some other form. A chain on such nodes can be made which eventually end in one or many  visualization nodes. A visualization node takes the data and renders it back in the display.

* The inheritance diagram for the nodes is provided below.

* The nodes are visual components with input and output connectors modeling a mathematical function.The input connectors represents data coming into the function and the output is the result of the function.The data node typically would not have input connectors and the visualization nodes would not typically have output connectors.The connection of all the nodes forms a directed graph. A graph can have any number of Function nodes, Data nodes (start points) and Visualization nodes (end points).

* There can be one or more such graphs in the environment.

* The environment can have multiple visualizations.

* The environment will have both a textual and graphical components facilitating users to write code as explicit commands but also formulate logic using a visual programming approach.

* The language will be homo-iconic such that data and code are represented in the same fashion. Providing users the flexibility to do many things including 
   * Move code around like data.
   * Distribute data/code across a network easily.
   * Have multiple representations for the code (graphical and textual)

* Each node has a Meta component (Meta-Node). There are two main meta-components that need to be managed and require their own backends. 

* Visual Component to help provide visualizations for both the graph representation of the data flow and the eventual rendering of visualization nodes.

* Users should start with a blank screen and have access to menus or other GUI components from where to begin the work.

* Multiple users should be able to use the system. It is not necessary that all users are the master but each user must be able to perform necessary functions in it once the master user initiates the session.

* There has to be at-least 3 GUI components
  1. A view that shows the Visualization Pipeline
  2. A Menu to have the list of sources and a File browser to load the data source from file
  3. A Menu to show a list of filters that can be applied.






* Users should be able to able to connect to a HPC resource. There has to be an easy way to work on the HPC in the backend while users have a clean and simple interface in the frontend. 

* The HPC resource has to be persistent. This means that HPC resource has to be associated with the session. So when multiple clients on multiple devices have to connect then will link to the same session then  they should also have the HPC backend available.

* Users should be able to use any device available to the and do these tasks. This includes CAVE, Tiled Walls, HMD's, Desktop computers tables or even a text terminal.



Data-Flow Component which provides the backend for dataflow computation across a distributed system.
1.2 Visual Component

Supports graphs and scientific visualizations.
Based on X3D or other open standards.
Use something pre existing software (looking for committee recommendations).
1.3 Dataflow Component

ParaViews data flow model can be leveraged here.
Pipeline semantics can be changed Eg: Interchanging between a reactive pipeline or a demand driven pipeline or a streaming pipeline or going with a more flexible backend such as ActiveMQ etc.
We will use the framework mentioned in the following link http://www.vtk.org/Wiki/VTK/Tutorials/New_Pipeline



2. Integrating with Distributed Computing Environment (DCE) (BC2) 

Business-Case 2 calls for a DCE backend to support the dataflow programming environment. Users should not only be able to use the local resources but also be able to schedule/allocate resources from within the Virtual Environment. We will expand the requirement from BC1 to include requirements from for integrating a DCE backend (specifically a HPC backend) into the framework. Dynamic resource management can be used to provide a means to emphasise a scalable environment targeted towards large scale data processing

2.1 Visual Dataflow Programming Language Environment

This is a “meta” capability of the language.
This meta-capability is the dataflow  framework.
The programming language needs to have some of its meta level capabilities exposed in the user environment. For example users should be able to add/remove resources to the backend or specify a different pipeline semantics. 
There is a graphical component and a textual component to this meta-level too allowing users to schedule resources either as commands or using graphical representations.
Additions and removal of resources on meta level will not affect the front end. Future development will consider a static “pool” of resources with the min-max range. A meta-Node protocol will need to be designed to do this.
2.2 Visual Component
Exposes the meta level of the computational backend.
Visual system configuration is done at this level.
Resource Store shows all the hardware available to the user.
Relocation of resources from the Resource Store to Active Resources.
Invoking the meta-level suspends all activity of the dataflow program frontend.
Exiting the meta-level resumes computation.

2.3 Data Flow Component
When additional resources are added the dataflow component replicates nodes to the new resources.
The front-end node becomes a proxy to all the backend nodes.
When users link, unlink and relink nodes at the frontend proxy then similar actions execute on the backend nodes.
Pipeline semantics are preserved vertically (across different nodes).
Horizontal pipeline semantics i.e. between proxy and backend nodes are explicitly defined. 
Results from the backend nodes are returned back to the proxy instantly.

3 . Ubiquitous Environment (BC3) 
Business Case 3 called for a ubiquitous environment where multiple sessions can be maintained. Users will relocate/translate parts or all or the pipeline to other physical environments without bringing down a session. A persistent storage of the current state of the environment will be accessible in other environments. 

3.1 Visual Component
When the meta-level is invoked it also exposes input-output devices and connected virtual environments along with the computational resources. 
Node migration performed by moving nodes into the virtual environment representations.

3.2 Distributed Database Component

A distributed database (mongo-db / couch-db) will be the persistent store for the system.
Storage accessible over network.
This is a meta module (a database reflecting the current state of the system).
When nodes are updated the information is reflected in the database.
The interconnected virtual environments can access the complete database at all times.
 



