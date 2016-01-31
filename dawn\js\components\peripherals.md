## [BooleanSensor.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/peripherals/BooleanSensor.js)
_Displaying Boolean Sensor Information in HTML_
* _Related Files:_ [`components/Peripheral.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/Peripheral.js)
* ReactClass `BooleanSensor` 
  * Hash `propTypes`: String `name` and Number `speed`
  * `render()`
    * Return DOM to display name of sensor and its value
* See [1-2](#docs)

## [GenericPeripheral.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/peripherals/GenericPeripheral.js)
_Displaying Default Peripheral for Bad Data_
* _Related Files:_ [`components/Peripheral.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/Peripheral.js)
* ReactClass "GenericPeripheral"
  * `getDefaultProps()`
    * Return error message
  * `render()`
    * Return DOM to display `getDefaultProps()` error
* See [1-2](#docs)

## [Motor.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/peripherals/Motor.js)
_Displaying Motor Data_
* _Related Files:_ [`components/Peripheral.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/Peripheral.js)
* ReactClass `Motor`
  * Hash `propTypes`: String `name` and Number `value`
  * `render()`
    * Return DOM to display name of motor
    * If value exists, show it; otherwise create a label saying "Disconnected"
* See [1-3](#docs)

## [ScalarSensor.js](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/peripherals/ScalarSensor.js)
_Displaying Scalar Sensor Data_
* _Related Files:_ [`components/Peripheral.js`](https://github.com/pioneers/daemon/blob/develop/dawn/js/components/Peripheral.js)
* ReactClass `Motor`
  * Hash `propTypes`: String `name` and Number `value`
  * `render()`
    * Return DOM to display name of sensor and create a progress bar of its value
* See [1-3](#docs)

## Docs
1. [React PropTypes](https://facebook.github.io/react/docs/reusable-components.html)
2. [React render() Referencing](https://facebook.github.io/react/docs/more-about-refs.html)
3. [React-Bootstrap Components](https://react-bootstrap.github.io/components.html)