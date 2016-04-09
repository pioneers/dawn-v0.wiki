#Dawn-Runtime API

**WARNING**: This merely describes the format of the objects/dictionaries as they are **received**, which is in Python is always like:
    
    { 'msg_type': <STRING>, 'content': <DICTIONARY> }

and in JavaScript is always like:

    { msgType: <STRING>, content: <OBJECT> }

To actually **send** data, you would use the `ansible.send_message` method in Python:

    ansible.send_message(<STRING>, <DICTIONARY>)

or the `Ansible.sendMessage` method in JavaScript:

    Ansible.SendMessage(<STRING>, <OBJECT>);

Additionally, all examples below are written as they would be seen from **runtime** (Python), but the JavaScript representations are very similar.

## Gamepad Data
Each entry in the `content` dictionary is a single gamepad, where the key is the gamepad index (0-3).

    {
        'msg_type': 'gamepad',
        'content': {
            0:{'axes': [0,0,0,0], 'buttons': [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0], 'connected': True, 'mapping': 'standard'}
        }
    }

* The `buttons` array has **16** entries, which are all `0` (not pressed) or `1` (pressed).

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
* `'peripheralType'`: LimitSwtich `'value'`: 1 for closed, 0 for open 
* `'peripheralType'`: LineFollower `'value'`: float
* `'peripheralType'`: Potentiometer `'value'`: float
* `'peripheralType'`: Encoder `'value'`: int that measures ticks
* `'peripheralType'`: TeamFlag `'value'`: no value
* `'peripheralType'`: ServoControl `'value'`: no value
* `'peripheralType'`: ColorSensor `'value'`: int
    * the last digit of `'id'` describes subcomponents
        * 1: red
        * 2: green
        * 3: blue
        * 4: luminosity
        * 5: hue
* `'peripheralType'`: MetalDetector `'value'`: int
    * positive if steel, negative if aluminum

## Current Robot Status
This refers to whether or not the robot is currently executing student code. A `'status'` of `0` means the robot is
not executing student code, while a `'status'` of `1` means the robot is executing student code.

    {
        'msg_type': 'UPDATE_STATUS',
        'content': {
            'status': { 'value': 0 }
        }
    }

## Alerts
The runtime can send arbitrary alerts to the UI.

    {
        'msg_type': 'ADD_ALERT',
        'content': {
            'payload': {
                'heading': 'This is an alert heading!',
                'message': 'This is an alert message. This should be informative.'
            }
    }

## Console Output
Console output from the execution of student code.

    {
        'msg_type': 'UPDATE_CONSOLE',
        'content': {
            'console_output': {
                'line': 'This is something printed from the student code.'
            }
    }

## Running Student Code
This tells runtime to execute the student code.

    {
        'msg_type': 'execute',
        'content': { 'code': 'while True:\n print 'test code'\n time.sleep(.05)' }
    }

This tells runtime to halt execution of student code.

    {
        'msg_type': 'stop',
        'content': {}
    }

This tells runtime to save the student code, but not execute it. 

    {
        'msg_type': 'save',
        'content': { 'code': 'while True:\n print 'test code'\n time.sleep(.05)' }
    }

    {
        'msg_type': 'game',
        'content': { 'enabled': true, 'autonomous':true , 'blue': true}
    }
## Renaming Sensors
Assigns a custom name to a sensor.

    {
        'msg_type': 'custom_names',
        'content': {
            'id': '3quawfkla23'
            'name': 'LeftColorSensor',
        }
    }

## Update Functionality
Before the uploading process begins, Dawn sends an empty "pre_update" message:

    {
        'msg_type': 'pre_update',
        'content': {}
    }

Once both the update package and its signature have been uploaded, Dawn will send an "update" message with
the filepaths of both files **on the robot.**

    {
        'msg_type': 'update',
        'content': {
            'update_path': <filepath of update file on robot>,
            'signature_path': <filepath of signature file on robot>
        }
    }