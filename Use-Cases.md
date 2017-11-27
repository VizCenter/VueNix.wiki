# The workflow has the following components.


* Session: A session is represents a connection where a user is connected to VueNix. Once they are connected they can create one or more data flow pipelines. 

* Pipeline: A pipeline is essentially a tree of nodes. There are three categories of nodes i.e. a data source node which is the starting data which has no inputs but just has an output. A sequence of algorithm nodes applied to one another. The algorithms a set of various algorithms applied to one another and a sink. Other users can join the session. The session can have one or more data flow pipelines


## Session

### Creating a session 

Each user can create one session with VueNix. The 1 on the ends of diagram indicates that one user can create one session. So one user can create one session in a VueNix Session. Once the session is established the user can create multiple visualization pipelines within the same session.

<img src="https://github.com/VizCenter/VueNix/wiki/images/Session.png" width="400">

### Joining a session

Multiple users can join the Visualization session. and also create multiple pipelines within the same session. At present there is no authenticating method for users and in essence all users can participate in the same session.

<img src="https://github.com/VizCenter/VueNix/wiki/images/JoinSession.png" width="400">

## Pipeline
