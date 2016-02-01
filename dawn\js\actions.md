## [EditorActionCreators.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/actions/EditorActionCreators.js)
_Creating Editor Modification Functions_
* _Related Files:_ [`components/Editor.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Ccomponents#editorjs), [`components/EditorToolbar.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Ccomponents#editortoolbarjs), [`constants/Constants.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cconstants#constantsjs), [`dispatcher/AppDispatcher.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cdispatcher#appdispatcherjs)
* Object `EditorActionCreators`
  * `readFilepath(filepath)`
    * Send filepath and file code to AppDispatcher with type `OPEN_FILE`
  * `openFile()`
    * Create Dialog to ask for Python file and call `readFilepath(filepaths[0])`
  * `saveFile(filepath, code)`
    * Wrapper for function `writeContents(filepath)`
      * Create file with code and send both to AppDispatcher with type `SAVE_FILE`
    * Create SaveDialog if file doesn't exist
    * Call `writeContents(filepath)`
  * `createNewFile()`
    * Send type `CLEAR_EDITOR` to AppDispatcher
  * `deleteFile(filepath)`
    * Delete file and send type `CLEAR_EDITOR` to AppDispatcher
  * `editorUpdate(newVal)`
    * Send current code to AppDispatcher with type `UPDATE_EDITOR`
* See [1-5](#docs)

## [GamepadActionCreators.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/actions/GamepadActionCreators.js)
_Creating Gamepad Communication Functions_
* _Related Files:_ [`constants/Constants.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cconstants#constantsjs), [`dispatcher/AppDispatcher.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cdispatcher#appdispatcherjs), [`stores/GamepadStore.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cstores#gamepadstorejs), [`utils/Ansible.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cutils#ansiblejs)
* Object `_needToUpdate`
  * Wrapper for `function(newGamepads)`
    * Checks if software timestamp doesn't match any gamepad timestamp
* Variable `_formatGamepadsForJSON`
  * Wrapper for `function(newGamepads)`
    * Creates arrays of arrays consisting of `{index: gamepad.index, axes: gamepad.axes}`
* Variable `_updateGamepadState`
  * Wrapper for `function()`
    * Send JSON data to Ansible and call `updateGamepads(newGamepads)` if `_needToUpdate`
* Variable `GamepadActionCreators`
  * `updateGamepads(gamepads)`
    * Send gamepad array to AppDispatcher with type `UPDATE_GAMEPADS`
  * `setUpdateInterval(delay)`
    * Set new interval to call `_updateGamepadState`
* See [4-5](#docs)

## [RobotActions.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/actions/RobotActions.js)
_Creating Functions to Deal with Motor/Peripheral Changes_
* _Related Files: [`components/Dashboard.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Ccomponents#dashboardjs), [`components/Editor.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Ccomponents#editorjs), [`constants/Constants.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cconstants#constantsjs), [`dispatcher/AppDispatcher.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cdispatcher#appdispatcherjs)
* Object `RobotActions`
  * `updateMotor(id, speed)`
    * Send id, value to AppDispatcher with type `UPDATE_MOTOR`
  * `updateMotor(id, value)`
    * Send id, value, `SENSOR_SCALAR` (as peripheralType) to AppDispatcher with type `UPDATE_PERIPHERAL`
  * `clearConsole()`
    * Send type `CLEAR_CONSOLE` to AppDispatcher
* See [4](#docs)

## Docs
1. [File System - Node.js](https://nodejs.org/api/fs.html)
2. [electron.remote](https://github.com/atom/electron/blob/master/docs/api/remote.md)
3. [electron.remote.dialog](https://github.com/atom/electron/blob/master/docs/api/dialog.md)
4. [Dispatcher Doc](https://facebook.github.io/flux/docs/dispatcher.html)
5. [lodash _ Doc](https://devdocs.io/lodash/)