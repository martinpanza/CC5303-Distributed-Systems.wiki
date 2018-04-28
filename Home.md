Welcome to the CC5303-Distributed-Systems wiki!

Please go cmake-build-debug with **cd cmake-build-debug**

1. run with:
**./CC5303-Distributed-Systems <Node-type> <ip> <port>**

If you want to run a C node:
**./CC5303-Distributed-Systems C localhost 26500**

or a T node:
**./CC5303-Distributed-Systems T localhost 26501**

2. after that use
**connect <ip> <port> <Node-type>**
to establish connections. It is not necessary to include Node-type from a C node. Please establish a connection from both sides.

Example for establishing one connection between to nodes:

From C node:
**connect localhost 26501**

From T node:
**connect localhost 26500 C**

3. Then you can send messages from C nodes using:
**message <ip> <port> <text>**

Example:
**message localhost 26500 Hola como estas!** 

