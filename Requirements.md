# The requirements are divided as follows.

* Multiple users should be able to use the system. It is not necessary that all users are the master but each user must be able to perform necessary functions in it once the master user initiates the session.

* Users should start with a blank screen and have access to menus or other GUI components from where to begin the work.

* The work that users will be doing is basically making scientific visualization pipelines or do data flow programming. Data flow programming will have a connected list of functions which start with a data source which will be connected to a chain of other functions. The consequent connected functions will take one or more such data sources and return another data-set which can link to other functions downstream. The flow will eventually end up in a sink. The sink is typically some visualization of the data but it could be an output to the network or into a file or database.

* Users should be able to able to connect to a HPC resource. There has to be an easy way to work on the HPC in the backend while users have a clean and simple interface in the frontend. 

* The HPC resource has to be persistent. This means that HPC resource has to be associated with the session. So when multiple clients on multiple devices have to connect then will link to the same session then  they should also have the HPC backend available.

* Users should be able to use any device available to the and do these tasks. This includes CAVE, Tiled Walls, HMD's, Desktop computers tables or even a text terminal.

* 

