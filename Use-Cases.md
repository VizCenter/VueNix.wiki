# This document describes various use-cases 

## Work in VR

### Creating a session 

A session is represents a connection where a user is connected to VueNix. Once they are connected they can create one or more data flow pipelines. Each user can create one session with VueNix. The 1 on the ends of diagram indicates that one user can create one session. So one user can create one session in a VueNix Session. Once the session is established the user can create multiple visualization pipelines within the same session.

<img src="https://github.com/VizCenter/VueNix/wiki/images/session.png" width="400">

### Joining a session

Multiple users can join the Visualization session. and also create multiple pipelines within the same session. At present there is no authenticating method for users and in essence all users can participate in the same session.

<img src="https://github.com/VizCenter/VueNix/wiki/images/JoinSession.png" width="400">

### GUI

As soon as a user joins into a session it is welcome with a GUI. The GUI has three components that can be viewed in the space.

* Source Menu
* Filter Menu
* Pipeline View

<img src="https://github.com/VizCenter/VueNix/wiki/images/gui.png" width="400">

### List Sources

We would now like to start making our Visualization pipeline. Any visualization pipeline begins with a source object. We can get the list of the source objects by looking at the Source Menu.

<img src="https://github.com/VizCenter/VueNix/wiki/images/sources.png" width="400">

### List Filters

Along with the sources we also need a list of filters. This can be found in the Filters Menu. Just like in the sources menu when we select the filters menu we will be shown a list of filters available that can be put onto the source.

<img src="https://github.com/VizCenter/VueNix/wiki/images/filters.png" width="400">

### Pipeline

A pipeline is essentially a tree of nodes. There are three categories of nodes i.e. a data source node which is the starting data which has no inputs but just has an output. A sequence of algorithm nodes applied to one another. The algorithms a set of various algorithms applied to one another and a sink. Other users can join the session. The session can have one or more data flow pipelines.

<img src="https://github.com/VizCenter/VueNix/wiki/images/pipeline.png" width="400">

### Node Types

The nodes that get added into the pipeline are of two basic types. The node provides an abstraction where one or many filters can be applied not only over the source but also on the filter itself. 

* Source
* Filter

<img src="https://github.com/VizCenter/VueNix/wiki/images/nodetypes.png" width="400">

### Adding Sources into pipeline

### Adding Filters into pipeline

### Removing Nodes from pipeline

### Overall View
## High Performance

## Ubiquitous 

<img src="https://github.com/VizCenter/VueNix/wiki/images/addfilters.png" width="400">

<img src="https://github.com/VizCenter/VueNix/wiki/images/addsources.png" width="400">



<img src="https://github.com/VizCenter/VueNix/wiki/images/GUI.png" width="400">

<img src="https://github.com/VizCenter/VueNix/wiki/images/GUIProxy.png" width="400">




<img src="https://github.com/VizCenter/VueNix/wiki/images/removenode.png" width="400">



<img src="https://github.com/VizCenter/VueNix/wiki/images/sessionubi.png" width="400">


<img src="https://github.com/VizCenter/VueNix/wiki/images/workspace.png" width="400">
