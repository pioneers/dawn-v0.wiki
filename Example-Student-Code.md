#Example Student Code
`stop_event` is an event that will be True once the "Stop" button is pressed. Once it is True, student code should stop running.

    def teleop(stop_event):
        while not stop_event.is_set():
            print "running"