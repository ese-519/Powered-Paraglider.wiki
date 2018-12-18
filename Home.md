The software efforts of our autonomous mini powered paraglider project involved interfacing with the Pixhawk flight control software, with which we used QGroundControl as our GUI. The software allows for several levels of control. It allows for interfacing with a wireless transmitter, editing of flight parameters, interfacing with onboard and external sensors, as well as utilization airframe models. 

The Pixhawk hardware requires a brief overview. Power is provided to the Pixhawk flight controller via an APM power module, which has an input for the battery, a passthrough output for the battery, and a 5 pin DF13 connector which connects to the power input on the Pixhawk itself. The power module regulates the battery power down to logic levels for the Pixhawk. The battery passthrough output can then be connected via a custom connector (in our case, a bullet connector to DuPont connector) to attach to the servo rail power. Servos connected to the Pixhawk via the row of pins along its bottom edge require external power, so we plug the battery power right to the + and - rails on an unused pin. Then, all the servos can receive that power. The ESC connects differently. The ESC should only connect to the ground and signal lines along the output, and the + rail should be bypassed. To connect our battery to the power module, servo rail, and ESC, we added another bullet connector output to the custom connector mentioned previously. 

Upon USB connection to a Pixhawk flight controller with an attach RC receiver, QGroundControl allows for immediate reading of input signals. Four basic signals - pitch, thrust, roll, and yaw - are all mapped to different “channels”, whose magnitudes are represented on linear scales. They are controlled on the transmitter end via joysticks. Another channel, representing flight modes, can be changed via a knob on the top of the transmitter. Any 2.4 GHz transmitter/receiver should work. 

The software allows the user to change a large number of flight parameters, depending on the needs of the flight. One important parameter to edit is the battery information (number of cells, charged voltage, drained voltage), so that the flight controller can be made aware of a full battery, and an empty battery, so that it won’t allow the user to fly on a drained battery. A common issue we ran into when trying to arm the Pixhawk was a “battery issues” notification, which we fixed typically by checking the battery parameters and making sure it matched the power we were providing (i.e., powering off of lab bench supplies at a lower voltage than the batteries it was expecting).

Pixhawk implements a number of safety protocols that we chose to deactivate through the parameter list in order to continue our flight, which we would turn off during testing (as these protocols would prevent the Pixhawk from arming). The most common error we'd run into would be that flight is not allowed when using USB power, which has an associated parameter that can be changed to allow arming while USB-connected. An important safety protocol that we did not bypass, with a hardware element, is the safety switch. To use the Pixhawk, a safety switch (button connected to 3 pin DF13 connector) must be used. The switch must be pressed for a moment right before trying to arm the Pixhawk.

We used the SDK associated with this software to program the board. As we were using software designed for flight, the software infrastructure required for flight was largely included. This proved to be a large and cumbersome software stack to work with as the development environment offers few features and testing and building the code was a long process. The major challenges that we completed include successfully mixing the commands for actuation control of the vehicle. 

To control our aircraft, we created a custom airframe type, within the Pixhawk environment, which allows us to create a totally customized control environment for our actuator setup. An airframe, within the Pixhawk environment, consists of a configuration file and a mixer file. 

The configuration file consists of a few sections. The first is human-readable flight documentation, describing the airframe and listing its inputs and outputs, based on each actuator. The next section is vehicle-specific parameters, including gains that can be tuned for various levels of autonomous flight and control. This can include flight parameters, such as minimum and maximum airspeed, as well as PID controls. The last two sections of the configuration file list the mixer type, which is the broader class of airframe (fixed wing, helicopter, etc), and lastly, a link to the associated mixer file.


The mixer files proved to be a significant challenge in this project. These files take in the input from the RC transmitter and transform them into the proper PWM outputs. Each actuator in the airframe requires its own block of code, where each line refers to its control output for a specific flight input (pitch, roll, etc). However, the documentation on these files is poor and their construction is arcane.  The system takes these numbers as inputs ranging from -1 to 1, and outputs them in the same scale. However, these numbers are scaled for manipulation to range from -10000 to 10000. The files are composed of several number lists in the following form:

<output rule count>
<output rule> <input lower bound(negative)> <input upper bound> <offset> <output lower bound> <output upper bound>


For example, to translate the ‘roll-right’ command from the PWM inputs we use the following line:

S: 0 0 0 20000  -10000    -10000 10000

‘S’ - the output is a servo motor
‘0’ - control group input selection. This is the default control group and directly maps commands like roll, pitch, yaw, and thrust.
‘0’ - index of the input in the control group. This input maps to roll. 
‘0’ - lower bound of the inputs. This is 0 because we only care about the positive value as only the positive roll values translate to the ‘right’ direction. 
‘20000’ - upper bound of the range. In order to utilize the full output range, the input scale must be of the same magnitude as the maximum scale (2).
‘-10000’ - offset applied to the input. This value translates the 0, 2 scale of the input into the -1, 1 range. 
‘-10000’ - lower bound of the output range. 
‘10000’ - upper bound of the output range. Using the lower numbers ensures the direct proportionality. 


However, the controls for servo 2 are more difficult to parse.
```
S: 0 0 20000 0    0        -10000   0
```

‘S’ - the output is a servo motor.
‘0’ - control group input selection. This is the default control group and directly maps commands like roll, pitch, yaw, and thrust.
‘0’ - index of the input in the control group. This input maps to roll. 
‘20000’ - lower bound of the inputs. This number is automatically interpreted as negative. 
‘0’ - upper bound of the range. In order to utilize the full output range, the input scale must be of the same magnitude as the maximum scale (2).
‘0’ - offset applied to the input. 
‘-10000’ - lower bound of the output range. 
‘0’ - upper bound of the output range. We only want the servo to travel half the possible distance.

We also altered the attitude controller code in order to complete our automation goals. This involved altering the code to allow for control of a paraplane rather than control of a standard plane. This involved altering calculations that use ‘yaw’ as an attitude controller. For instance, When the position controller commands an attitude adjustment to achieve a turn, a component of the turn in certain situations comes from the yaw command. In order to properly calculate the roll for the powered paraglider this component must be eliminated. 
	
We encountered several software issues that we decided to bypass rather than surmount because they were of questionable value to the project. For instance, we tried to build the simulation environment for the pixhawk software. However, this proved to be difficult on the OSX development environment. The only free fixed-wing flight simulator available was the Gazebo flight simulator. However, Gazebo failed to build in the PX4 context even though the application ran and built fine on its own. We attempted several fixes, including installing different versions to find a compatible one. We also attempted to manually resolve the build errors by altering the simulation environment code but this failed as well. 

We followed the official Pixhawk instructions for uploading custom firmware files (https://docs.px4.io/en/config/firmware.html)