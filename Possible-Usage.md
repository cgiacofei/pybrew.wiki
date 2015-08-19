## Components
### Vessel
The vessel should be the primary interface for interacting with the brewery.

>**Attributes:**
>* Name
>* Capacity
>* PID Object
>* Pump

### PID
PID controller.  Accepts temperature readings as input and outputs a duty cycle.

>**Attributes:**
>* Input Channel
>* Output Channel
>* PID Gains -> {'Kp': 0.0, 'Ki': 0.0, 'Kd': 0.0,}
>* Output Limits -> {'min': 0, 'max': 100}
>* Previous Input Value
>* Temperature Setpoint
>* Error (setpoint - current temperature)

>**Methods**


## Desired Usage
    # create a PID object
    hlt_pid = PID(temp_sensor, heating_element)

    # create a hot liquor tun that uses the PID
    hlt_vessel = Vessel(
        name = 'Hot Liquor',
        capacity = '15 gal',
        PID = hlt_pid,
        pump = hlt_pump
    )

    # read temperature from hot liquor tun
    current_temp = hlt_vessel.temp()

    # check the current temperature setpoint of hot liquor tun
    # set the temperature setpoint with same function
    current_setpoint = hlt_vessel.setpoint(setpoint=None)
    hlt_vessel.setpoint(setpoint=150)
