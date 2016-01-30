## Ansible.js
_Sending Data to runtime_
* _Related Files:_ `actions/GamepadActionCreators.js`, `components/Editor.js`, `dispatcher/AppDispatcher.js`
* If runtime sends info to `http://127.0.0.1:5000/`, the console log stops being flooded with error messages.
* If message received, set message type (`UPDATE_PERIPHERAL`, etc) and send both type and date to AppDispatcher.
* Variable `Ansible`
  * `_send(obj)`
    * Send a JSON message to runtime
  * `sendMessage(msgType, content)`
    * Create JSON file with {header: {msgType}, content: content} and call `this._send(msg)`

## Docs
1. [Flux Dispatcher Docs](https://facebook.github.io/flux/docs/dispatcher.html)
2. [Socket-IO Docs](http://socket.io/docs/#)