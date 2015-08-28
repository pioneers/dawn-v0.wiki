# Overview
## Architecture
Dawn is divided into two parts with their own subfolders:
- [[Dawn App]] (formerly Daemon) is the actual web application that students use, with two components:
    - The **server**, which will be running on the robot. Developed with NodeJS.
    - The frontend **client** served by the server, which students will see in their web browser.
      Developed with ReactJS.
- [[Dawn Runtime]] (formerly Griff), a python based platform for executing student code and controlling
  the hardware.

## Communication
The three components in play here are the *server*, the *client*, and the *runtime*.
Here is a list of the communication methods the different components use:

- The client and server communicate using HTTP and socket.io.
- The server and the runtime communicate via ZeroMQ.
- The client and the runtime have no direct way to communicate, but use `ansible`. `ansible` appears as socket.io     
  to the client and ZMQ to the runtime.

[[images/DawnArchitecture.png]]
