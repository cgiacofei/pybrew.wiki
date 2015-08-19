PID controller.  Accepts temperature readings as input and outputs a duty cycle.

**Attributes:**
>**_Input Channel_**
>Sensor object to use for reading temperature values

>**_Output Channel_**
>Heating object to recieve PWM

>**_PID Gains_**  
>{'Kp': 0.0, 'Ki': 0.0, 'Kd': 0.0,}

>**_Output Limits_**  
>{'min': 0, 'max': 100}

>**_Previous Input Value_**  
>Input value from the previous

>**_Temperature Setpoint_**  
>Setpoint used for all PID calculations


**Methods**
>**_setpoint(\*\*kwargs)_**  
>Sets the PID controller to target a specific temperature or hold a constant duty cycle
>
>Keyword Arguments:
> - temperature: Desired temperature (auto)
> - duty: Desired duty ration (manual)
> - Iterm: Integral value to start with
> - Dterm: Derivative value to start with
>
>If no arguments are given return the current setpoint

>**_read_temp()_**  
>Return the current temperature reading

>**_update()_**  
