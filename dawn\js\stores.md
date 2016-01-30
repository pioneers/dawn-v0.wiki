## EditorStore.js
_Buffering Editor Information_
* _Related Files:_ `actions/EditorActionCreators.js`, `components/Editor.js`, `constants/Constants.js`, `dispatcher/AppDispatcher.js`
* `_editorData`
  * Stores filepath, currently saved code, and current code (latestSaveCode vs editorCode)
* `EditorStore`
  * An object that added features to EventEmitter
  * `emitChange()`
    * Sends out `change` signal
  * `getFilepath()`, `getLatestSaveCode()`, `getEditorCode()`
    * Collects requested information from `_editorData`
  * `dispatchToken`
    * Mass register various `ActionTypes` and call relevant functions if activated
* `openFile(payload)`
  * Update `_editorData` and call `emitChange()`
  * Built-in delay to prevent interference between messages?
* `saveFile(payload)`
  * Update latestSaveCode, filepath and call `emitChange()`
* `clearEditor()`
  * Reset `_editorData` and call `emitChange()`
* `editorUpdate(payload)`
  * Change only the code displayed and call `emitChange()`
* See [1-4](#docs)

## GamepadStore.js
_Buffering Gamepad Information_
* _Related Files:_ `actions/GamepadActionCreators.js`, `constants/Constants.js`, `dispatcher/AppDispatcher.js`
* Set initial Gamepad update delay to 50ms
* `gamepads`
  * Array of current gamepad states
* `GamepadStore`
  * An object that added features to EventEmitter
    * `emitChange()`
      * Sends out `change` signal
    * `getGamepads()`
      * Get `gamepads`
    * `dispatchToken`
      * Assign `UPDATE_GAMEPADS` to AppDispatcher and call function if activated
* `handleGamepadUpdates`
  * Wrapper for `function(action)`
    * Set gamepads to new values and call `emitChange()`
* See [1, 3-4](#docs)

## RobotInfoStore.js
_Buffering Robot State Information_
* _Related Files:_ `actions/RobotActions.js`, `components/App.js`, `constants/Constants.js`, `dispatcher/AppDispatcher.js`
* `_robotInfo`
  * Stores consoleData, connectionStatus, isRunningCode, batteryLevel
* `RobotInfoStore`
  * An object that added features to EventEmitter
  * `emitChange()`
    * Sends out `change` signal
  * `getConsoleData()`, `getConnectionStatus()`, `getIsRunningCode()`, `getBatteryLevel()`
    * Collects requested information from `_robotInfo`
  * `dispatchToken`
    * Mass register various `ActionTypes` and call relevant functions if activated
* `handleUpdateStatus(action)`
  * Negate isRunningCode and call `emitChange()`
* `handleUpdateBattery(action)`
  * Update batteryLevel and call `emitChange()`
* `handleStopCheck(action)`
  * Depends on earlier code to test whether code is coming in at least every second
  * Call `emitChange()` if connectionStatus changes
* `handleConsoleUpdate(action)`
  * Add new information to console
  * If console has more than 20 lines, remove the first and shift accordingly
* `handleClearConsole(action)`
  * Empty consoleData array
* See [1, 3-5](#docs)

## RobotPeripheralStore.js
_Buffering Robot Sensor Information_
* _Related Files:_ `actions/RobotActions.js`, `components/FinalCompPeripheralList.js`, `constants/Constants.js`, `dispatcher/AppDispatcher.js`
* `_peripheralData`
  * Stores motors and peripherals
* `RobotPeripheralStore`
  * An object that added features to EventEmitter
  * `emitChange()`
    * Sends out `change` signal
  * `getMotors()`, `getPeripherals()`
    * Collects requested information from `_peripheralData` as arrays
  * `dispatchToken`
    * Mass register various `ActionTypes` and call relevant functions if activated
* `reapMotor(id)`
  * Remove motor from `_peripheralData` after 3 seconds
  * Call `emitChange()` twice'
* `handleUpdateMotor(action)`
  * If motor exists, prevent deletion; otherwise create a new motor into `_peripheralData`
  * Update values for motor
  * Set deletion timer to call `reapMotor`
  * Call `emitChange()`
* `handleUpdatePeripheral(action)`
  * Add new peripheral based on id and call `emitChange()`
* See [1, 3-6](#docs)

## Docs
1. [Events Node.js](https://nodejs.org/api/events.html)
2. [process Node.js](https://nodejs.org/api/process.html)
3. [Flux Dispatcher](https://facebook.github.io/flux/docs/dispatcher.html)
4. [npm object-assign](https://www.npmjs.com/package/object-assign)
5. [lodash Docs](https://devdocs.io/lodash/)
6. [setTimeout() MDN](https://developer.mozilla.org/en-US/docs/Web/API/WindowTimers/setTimeout)