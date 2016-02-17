#Dawn-Runtime API
**WARNING**: All examples below are written for **runtime** (in other words, in Python).
For Dawn, replace all Python dictionaries with JavaScript objects, and `'msg_type'` with `msgType.`

## Gamepad Data
Each entry in the `content` dictionary is a single gamepad, where the key is the gamepad index (0-3).

    {
        'msg_type': 'gamepad',
        'content': {
            0:{'axes': [0,0,0,0], 'buttons': [0,0,0,0,0,0,0,0,0,0,0,0,0,0], 'connected': True, 'mapping': 'standard'}
        }
    }

## Peripheral Data
This includes all smartsensors and motor data.
Currently valid values for `'peripheralType'` include: `'SENSOR_SCALAR'`, `'SENSOR_BOOLEAN'`, `'MOTOR_SCALAR'`.

    {
        'msg_type': 'UPDATE_PERIPHERAL',
        'content': {
            'peripheral': {
                'name': 'LeftColorSensor',
                'peripheralType': 'SENSOR_SCALAR',
                'value': 0.976,
                'id': '3quawfkla23'
            }
        }
    }

## Current Robot Status
This refers to whether or not the robot is currently executing student code. A `'status'` of `0` means the robot is
not executing student code, while a `'status'` of `1` means the robot is executing student code.

    {
        'msg_type': 'UPDATE_STATUS',
        'content': {
            'status': { 'value': 0 }
        }
    }