## [AlertActions.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/actions/AlertActions.js)
_Dealing with Alerts_
* Object `AlertActions`
  * `addAlert(heading, message)`
    * Send heading and message to AppDispatcher with type `ADD_ALERT`
  * `removeAlert(alert)`
    * Send alert to AppDispatcher with type `REMOVE_ALERT`

## [EditorActionCreators.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/actions/EditorActionCreators.js)
_Creating Editor Modification Functions_
* Object `EditorActionCreators`
  * `readFilepath(filepath)`
    * Send filepath and file code to AppDispatcher with type `OPEN_FILE`
  * `openFile()`
    * Create Dialog to ask for Python file, then call `readFilePath`.
    * Save this file as `lastFile` in `localStorage` for easy opening on start next time
  * `saveFile(filepath, code, callback)`
    * Wrapper for function `writeContents(filepath)`
      * Create file with code and send arguments to AppDispatcher with type `SAVE_FILE`
    * Prompt creating new Python file if file doesn't exist
    * Call `writeContents(filepath)`
  * `createNewFile()`
    * Remove `lastFile` from `localStorage` (Don't open on start)
    * Send type `CLEAR_EDITOR` to AppDispatcher
  * `deleteFile(filepath)`
    * Delete file and send type `CLEAR_EDITOR` to AppDispatcher
  * `editorUpdate(newVal)`
    * Send current code to AppDispatcher with type `UPDATE_EDITOR`

## [GamepadActionCreators.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/actions/GamepadActionCreators.js)
_Creating Gamepad Communication Functions_
* Boolean `_needToUpdate`
  * Checks if main timestamp doesn't match any gamepad timestamp
* String `_formatGamepadsForJSON`
  * Creates gamepad information consisting of `{index: gamepad.index, axes: gamepad.axes, buttons: [Button Array]}`
  * Bug in Windows creates fake Gamepads; these are filtered out by forcing mapping compliance
* Void `_updateGamepadState`
  * Send JSON data to Ansible and call `updateGamepads(newGamepads)` if `_needToUpdate`
* Object `GamepadActionCreators`
  * `updateGamepads(gamepads)`
    * Send gamepad array to AppDispatcher with type `UPDATE_GAMEPADS`
  * `setUpdateInterval(delay)`
    * Set new interval to call `_updateGamepadState`

## [RobotActions.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/actions/RobotActions.js)
_Creating Functions to Deal with Peripheral Changes_
* Object `RobotActions`
  * `updatePeripheral(id, value)`
    * Send id, value, `SENSOR_SCALAR` (as peripheralType) to AppDispatcher with type `UPDATE_PERIPHERAL`
  * `clearConsole()`
    * Send type `CLEAR_CONSOLE` to AppDispatcher
  * `updateConnection(connectionStatus)`
    * Send current status as `payload` to AppDispatcher with type `UPDATE_CONSOLE`