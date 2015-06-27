Welcome to the wiki for this project (whatever it's named)!

# Application Architecture

This control system is divided into two components:
- [[Dawn]] (formerly Daemon), a node.js based web application
- [[Griff]] (probably should change this name), a python based platform for executing usercode and controlling hardware.

Both components are executed on a Linux platform (we typically use Ubuntu 14.04 for ARM) and users interact with the software by accessing a web site hosted on the platform.

The source code for Dawn is in `app/`, and the source for Griff is in `griff/`. You can read information about each platform at its respect wiki page: [[Dawn]] [[Griff]]

# Interprocess Communication

Dawn and Griff use ZeroMQ to send data between each other.