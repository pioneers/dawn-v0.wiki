## [App.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/App.js)
_Displaying Dawn_
* _Related Files:_ [`js/index.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs#indexjs)
* ReactClass "Dawn" (`displayName`)
  * `getInitialState()` sets default parameters for Arrays `steps` and `consoleData`, Bools `isRunningCode` and `connectionStatus`, and Number `batteryLevel`
  * `componentDidMount()`
    * Import steps for React-Joyride
    * Add listener to `updateRobotInfo()`
  * `componentWillUnmount()`
    * Remove listener to `updateRobotInfo()`
  * `updateRobotInfo()`
    * Get new values from `RobotInfoStore`
  * `addSteps(steps)`
    * Either adds the new step or returns `false`
  * `addTooltip(data)` and `startTour()` are self-explanatory
  * `completeCallback(steps, skipped)`
    * Stops the tour and prevents it from starting automatically
  * `render()`
    * DOM to incorporate all the other DOMs (`DNav`, `Joyride`, `Dashboard`)
* See [1-4, 9](#docs)

## [ConsoleOutput.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/DNav.js)
_Displaying Console Output_
* _Related Files:_ `Editor.js`
* ReactClass `ConsoleOutput`
  * `render()`
    * DOM to create a collapsible/hide-able console screen
* See [1-5](#docs)

## [DNav.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/DNav.js)
_Displaying the Navigation Bar_
* _Related Files:_ `App.js`
* ReactClass "DNav" (`displayName`)
  * `render()`
    * DOM to specify how to display navigation bar at top of the page
* See [1-4](#docs)

## [Dashboard.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/Dashboard.js)
_Displaying the Editor, Gamepads, and Peripherals Together_
* _Related Files:_ `App.js`, `Editor.js`, `FinalCompPeripheralList.js`, `Gamepads.js`, `Peripheral.js`, `PeripheralList.js`, [`actions/RobotActions.js`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Cactions#robotactionsjs)
* ReactClass "Dashboard" (`displayName`)
  * `render()`
    * DOM to specify how to display grid of Gamepads, Editor, and Peripheral data
* See [1-4](#docs)

## [Editor.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/Editor.js)
_Display the Editor_
* _Related Files:_ `ConsoleOutput.js`, `EditorClasses.js`, `EditorToolbar.js`
* ReactClass
  * `getInitialState()`
    * Hash containing `showConsole`, `filepath`, `latestSaveCode`, `editorCode`, `editorTheme`
  * `componentDidMount()`
    * Keybinds are always listened for and override default `CTRL/`COMMAND-S` usage
    * Open the last file if in memory
    * Set listeners to call `updateEditorData()`
  * `compnentWillUnmount()`
    * Revert `CTRL/COMMAND-S` back to default usage
    * Remove `updateEditorData()` listener
  * `updateEditorData()`
    * Use `EditorStore` functions to save newest information
  * `openFile()`, `createNewFile()`, `deleteFile()`
    * Warn user of changes before calling `EditorActionCreators` functions
  * `saveFile()`, `editorUpdate(newVal)`, `clearConsole()`, `hasUnsavedChanges()`, `changeTheme(theme)` is self-explanatory
  * `toggleConsole()`
    * Hide/Show Console and then resize the Editor
  * `startRobot()` and `stopRobot()`
    * Send Ansible information to work with
  * `generateButtons()`
    * Return Objects of String `groundId` and Array `buttons` containing `EditorButton`
  * `pathToName(filepath)`
    * Gets relative filepath or default to '[ New File ]'
  * `themes`
    * Current listing of available brace editor themes
  * `render()`
    * Set `consoleHeight` and `editorHeight`
    * Return DOM including `EditorToolbar`, `AceEditor`, and `ConsoleOutput`
* See [1-5, 7-8](#docs)

## [EditorClasses.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/EditorClasses.js)
_Display Individual Buttons_
* _Related Files:_ `Editor.js`
* Class `EditorButton`
  * `constructor(name, text, callback, glyph, disabled)`
  * `render(key)`
    * DOM to create tooltip, icon, and listeners for the button
* See [1-4](#docs)

## [EditorToolbar.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/EditorToolbar.js)
_Display Button Toolbar and Theme Drop-down_
* _Related Files:_ `Editor.js`, `EditorClasses.js`, [`actions/EditorActionCreators.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/actions/EditorActionCreators.js)
* ReactClass
  * Hash `propTypes` requires Array `buttons` and Bool `unsavedChanges`
  * `renderToolbar()`
    * DOM to specify how buttons should be organized in toolbar and display individual buttons by `EditorButton.render()`
  * `render()`
    * DOM to specify how to display a pulldown to choose Editor Theme and calls `renderToolbar()`
* See [1-5](#docs)

## [FinalCompPeripheralList.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/FinalCompPeripheralList.js)
_Test Connection and Get Peripheral Data for Display_
* _Related Files:_ `Dashboard.js`, `Peripheral.js`, `PeripheralList.js`, [`stores/RobotPeripheralStore.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/stores/RobotPeripheralStore.js)
* ReactClass `FinalCompPeripheralList`
  * `getInitialState()`
    * Create an empty `peripherals` array
  * `onChange()`
    * Updates `peripherals` data and notifies any listeners
  * `componentDidMount()`
    * Runs after initialization to set a listener in `RobotPeripheralStore` and run `onChange()`
  * `componentWillUnmount()`
    * Runs before total shutdown; removes listener in `RobotPeripheralStore`
  * `render()`
    * DOM to specify how to organize peripherals with `PeripheralList`
    * If there is no connection, just display a default error message
* See [1-5](#docs)

## [GamepadItem.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/GamepadItem.js)
_Display Individual Gamepad Information_
* _Related Files:_ `Gamepads.js`, [`graphic/gamepad.png`](https://github.com/pioneers/daemon/blob/develop/dawn/static/graphics/gamepad.png)
* ReactClass "GamepadItem" (`displayName`)
  * Hash `propTypes` contains Object `gamepad` and Number `index`
  * `roundedValues()`
    * Specify significant digits for axis and button information
  * `renderHeader()`
    * Return DOM to number Gamepads
  * `getInitialState()`
    * Prevent modal window from appearing at initialization
  * `closeModal()`
    * Hide modal window
  * `openModal()`
    * Show modal window
  * `render()`
    * DOM to specify how to show individual gamepads
    * If there are none, cut DOM short
    * Otherwise, create a button on each to show a picture of a Gamepad, its current button information, and its current axis information after being run through `roundedValues()`
* See [1-6](#docs)

## [Gamepads.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/Gamepads.js)
_Display All Gamepads and Get Gamepad Data_
* _Related Files:_ GamepadItem.js, [`stores/GamepadStore.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/stores/GamepadStore.js)
* ReactClass "Gamepads" (`displayName`)
  * Hash `getInitialState`
    * Return Hash of buffered Gamepad data at initialization
  * `onChange()`
    * Updates Gamepad Data and notifies any listeners
  * `componentDidMount()`
    * Runs after initialization to set a listener in `GamepadStore`
  * `componentWillUnmount()`
    * Runs before total shutdown; removes listener in `GamepadStore`
  * `renderInterior()`
    * Return DOM of individual Gamepad information or give a default of no Gamepad connected
  * `render()`
    * DOM to specify how to organize Gamepad groupings
* See [1-5](#docs)

## [JoyrideSteps.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/JoyrideSteps.js)
_Joyride Step Text_
* _Related Files:_ `App.js`
* Array of Hashes consisting of `title`, `text`, `selector`, `position`, `type`

## [Peripheral.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/PeripheralList.js)
_Get an Individual Peripheral DOM_
* _Related Files:_ `Dashboard.js`, `FinalCompPeripheralList.js`, [`constants/Constants.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/constants/Constants.js), [`/peripherals`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Ccomponents%5Cperipherals)
* Hash `typesToComponents` contains `MOTOR_SCALAR`, `SENSOR_BOOLEAN`, `SENSOR_SCALAR` keys
* ReactClass `Peripheral`
  * Hash `propTypes` requires String `peripheralType`
  * `determinePeripheralComponent()`
    * Returns the DOM template to show specific type of component
  * `render()`
    * ReactClass `SpecificPeripheralComponent` is either the template of component or a `GenericPeripheral`
    * DOM to specify how to organize `SpecificPeripheralComponent` displays
* See [1-2](#docs)

## [PeripheralList.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/PeripheralList.js)
_Display All Peripherals_
* _Related Files:_ [`components/Dashboard.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/Dashboard.js), [`components/FinalCompPeripheralList.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/FinalCompPeripheralList.js)
* ReactClass `PeripheralList`
  * `getDefaultProps`
    * Wrapper function to set header as 'PeripheralList'
  * `render()`
    * DOM to specify how to organize overall peripheral displays
* See [1-2, 4](#docs)

## Docs
1. [React-Bootstrap Components](https://react-bootstrap.github.io/components.html)
2. [React Top-Level API](https://facebook.github.io/react/docs/top-level-api.html)
3. [React Component API](https://facebook.github.io/react/docs/component-api.html)
4. [React Component Specs and Lifecycle](https://facebook.github.io/react/docs/component-specs.html)
5. [lodash Documentation](https://lodash.com/docs)
6. [Numeral.js](http://numeraljs.com/)
7. [Mousetrap](https://craig.is/killing/mice)
8. [brace examples](https://github.com/thlorenz/brace/tree/master/example)
9. [React-Joyride](https://github.com/gilbarbara/react-joyride)