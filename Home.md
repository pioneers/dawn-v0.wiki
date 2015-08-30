# Overview
## Architecture
* Dawn is the applications students will see and use when
  programming and testing their robots. Dawn is divided into two components:
  - The **server**, which will be running on the robot. Developed with NodeJS.
  - The frontend **web client** served by the server, which students will
    see in their web browser. Developed with ReactJS.

* Runtime (formerly griff) is a python based platform for executing student code
  and controlling the robot hardware.

## Communication
The three components in play here are *Dawn server*, the *Dawn client*, and the *Runtime*.
Here is a list of the communication methods the different components use:

- Dawn's client and server communicate with each other using HTTP and socket.io.
- Dawn's server and Runtime communicate via ZeroMQ.
- Dawn's client and Runtime have no direct way to communicate, but use `ansible`. `ansible` appears as socket.io     
  to the client and ZMQ to the runtime.

[[images/DawnArchitecture.png]]
