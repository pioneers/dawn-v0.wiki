## [FinalCompPeripheralList.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/FinalCompPeripheralList.js)
_Template to Test Connection and Get Peripheral Data_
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
_Template to Display Individual Gamepads_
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
_Template to Display All Gamepads and Get Gamepad Data_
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
* _Related Files:_ App.js
* Array of Hashes consisting of `title`, `text`, `selector`, `position`, `type`

## [Peripheral.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/PeripheralList.js)
_Template to List an Individual Peripheral_
* _Related Files:_ Dashboard.js, FinalCompPeripheralList.js, [`constants/Constants.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/constants/Constants.js), [`/peripherals`](https://github.com/pioneers/daemon/wiki/dawn%5Cjs%5Ccomponents%5Cperipherals)
* Hash `typesToComponents` contains `MOTOR_SCALAR`, `SENSOR_BOOLEAN`, `SENSOR_SCALAR` keys
* ReactClass `Peripheral`
  * Hash `propTypes`
    * Require `peripheralType` to always have String type
  * `determinePeripheralComponent()`
    * Returns the DOM template to show specific type of component
  * `render()`
    * ReactClass `SpecificPeripheralComponent` is either the template of component or a `GenericPeripheral`
    * DOM to specify how to organize `SpecificPeripheralComponent` displays
* See [1-2](#docs)

## [PeripheralList.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/PeripheralList.js)
_Template to List All Peripherals_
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