Welcome to the CC5303-Distributed-Systems wiki!

Please go to cmake-build-debug with **cd cmake-build-debug**

1. Run with:
**./CC5303-Distributed-Systems <Node-type> <ip> <port> <name>**

If you want to run a C node:
**./CC5303-Distributed-Systems C localhost 26500 C1**

or a T node:
**./CC5303-Distributed-Systems T localhost 26501 T1**

2. After that use
**connect <ip> <port> <Node-type>**
to establish connections. It is not necessary to include Node-type from a C node. Please establish a connection from both sides.

Example for establishing one connection between to nodes:

From C node:
**connect localhost 26501 T**

From T node:
**connect localhost 26500 C**

3. You need to select a node and execute:
**start_server**

4. Then you can send messages from C nodes using:
**message <ip> <port> <text>**

Example:
**message localhost 26500 Hola como estas!** 

5. You can stop the server by making:
**stop_server**

6. To migrate please do:
**migrate <ip> <port> <destiny-node-type>**

Example for migrating to a T node:
**migrate localhost 26600 T**

7. If you want a server to be a normal node again without migrating you could do:
**back_to_normal**

On T2 branch, which has the same contents as master branch, only one server is supported and it allows migration.

On T3 branch, two different server nodes are supported. However, they have to be static as migrating is not supported.

For any questions, please refer to Alonso Reyes, sitted right in front of you.