# Server at [server] reports wire version 0, but this version of PyMongo requires at least 2 (MongoDB 2.6)

<!-- Deprecated FAQ entry, only necessary for Alfred 2 (v0.2b5) -->


This problem currently occurs most often after installing Alfred on a new machine or after reinstalling it. It is caused versions of the package PyMongo that are newer than version 2.6. Alfred uses PyMongo to transmit data to the online database Mortimer, but the server currently can't communicate with the newest version of PyMongo. 

Fortunately, the solution is quick and easy. Just downgrade your installation of PyMongo to version 2.6 by typing the following code into the terminal and pressing enter:

```
pip uninstall pymongo
 
pip install pymongo==2.6
```