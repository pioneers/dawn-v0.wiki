# Deploying and Running on Frank the Robot
## Connecting
1. **Ethernet** - Gives Frank internet access
    * Plug an ethernet cable from the wall into Frank. Frank will now be connected to the pioneers network.
1. **Frank's Onboard Router**
    * If you plug Frank's onboard router into the BeagleBone, a network called "IAmFrank" shows up.
      Connect to it, then you can access Frank:
        * Static IP: 192.168.0.1
        * Username: ubuntu
        * Password: temppwd
    * So SSH would: `ssh ubuntu@192.168.0.1` and then type in the password. Frank can be slow to respond.

## Usage
Assuming everything is installed:

1. SSH onto Frank, and start everything by running `npm start` in the daemon/app folder and
   `python drive.py` in the daemon/griff folder.
1. On your machine, load up 192.168.0.1:3000 in your browser and also plug in a gamepad controller.
1. Hope that everything works.

**NOTE**: If when running the python file you get an "address already in use" error, run `ps` to find the PID of the python process responsible and `kill -9 <PID>`. Then try again.

## Currently Working:
* Dawn/Dawn repo is on Frank, in ~/daemon
* Running the server and drive.py both work.
* Driving with joysticks works.

## TODO:
* Editor in Dawn
* Uploading and executing student code on Frank
* Getting and displaying sensor data

## Uploading Dawn without Internet on Frank
The best way to update Dawn on Frank is to connect Frank to pioneers and then `git pull` the latest version. However, I have not been able to do that successfully. Instead, you can:

1. Run `npm install` in the app folder of Dawn to make sure all the required modules are installed, since `npm install` obviously won't work on Frank.
1. Package the daemon folder by running `tar -cvzf daemon.tar.gz daemon` in the folder where Dawn is located. Then, use scp to move the daemon.tar.gz onto Frank.
1. SSH onto Frank, and unpackage Dawn by running `tar -xvzf daemon.tar.gz`.

Unfortunately, the zmq module will not work like the others when it is copied over. If there is a pre-existing version of Dawn on Frank, you may just be able to copy the nan, bindings, and zmq modules from node_modules in the old daemon/app and put those in the node_modules folder of your new daemon/app. Otherwise:

1. Find the tarballs for the nan, bindings, and zmq modules. They should already be on Frank, in the $HOME directory. If not, run `npm view <PACKAGE_NAME> dist.tarball` to get a link to the tarball, which you can download onto your machine. Use scp to get these onto Frank, and put them in the daemon/app folder.
1. In the daemon/app folder, run `npm install <TARBALL_FILENAME>` for each of the nan, bindings, and zmq module tarballs (bindings and nan should be installed before zmq).
1. If you get an error while installing zmq's module saying something about modification times being in the future, check the date on Frank by running `date`. If it is off, set the date to the correct date by running `sudo date --set="19 July 2015 14:55:00"` (replace with actual date).
1. Everything should now be set up. You can run Dawn using the instructions above.