## Powering the Robot

The 4WD Robot consists of two systems, the motors which handle the locomotion of the robot and the Raspberry Pi which controls the motors and handles the external components such as the ESP32 Cam and the HC-S04. Due to the differences of power requirements for both components have their own separate power supply. The motor system requires 8 AA batteries to power optimally while the Raspberry Pi requires a power source around 5V and 3A.

To power the 4WD Robot ensure that the power supply for both systems are connected and sufficiently charged.

## Connecting the Bluetooth Controller

The locomotion of the 4WD Robot is at the moment controlled entirely using a Bluetooth controller. The currently supported controller is a Nintendo Pro Controller. To connect the controller port the small round button next to the USB Type-C port if necessary select the Pro Controller option from the Bluetooth menu.

Button mapping for the Pro Controller can changed from the `pro-controller.json' file.

```python
>>> "BTN_A": 305
```
_The `pro-controller.json` file consists of the Button Input referenced in `run_robot.py` and it's corresponding evdev input code_

## Running the ESP32 Cam

Due to the low-level nature of the ESP32 Cam the `MicroPython` library is used to run the Cam. In the `Thonny IDE`, type the command, `execfile('webcam.py')` after which the ESP32 Cam should be operational.

## Running the Main Driver File

Open a terminal window and run the `run_robot.py` file using the command `python3 run_robot.py`.

## Running the GUI Application

To run the GUI application open `IDLE 3` and run the `gui.py` file.