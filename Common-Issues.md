## I started a test with the Vibes program but the vibe table isn't moving at all. The Vibes program doesn't even show any errors.

Assuming the power supply is on, this is most likely an issue with Klipper. Open the Klipper dashboard by going to `localhost` in the web browser. If an error is shown in orange, red, or blue, such as "Printer is not ready" or "MCU cannot be reached", then click Firmware Restart. Once restarted, if Klipper status is Standby/Ready then try the test again.

If that still doesn't work, restart the computer and confirm once restarted that Klipper has the correct status.

***

## The logged data isn't changing with time or doesn't make any sense.

This is likely an issue with the physical connection between the accelerometer and the ESP32. Confirm that the connections match the following:

White (CS) -> 26\
Yellow (SDO) -> 25\
Green (SCL) -> 33\
Blue (SDA) -> 32\
Red (3V3) -> 3V3\
Black (GND) -> GND

Make sure these connections are firmly connected in the breadboard and are not in contact with each other

***

## The data is noisy or has anomalies.

If the data is noisy, this could be the result of mechanical issues with the device. Ensure all loose screws are tightened and belt is tensioned appropriately. Try varying the belt tension throughout a test to fine-tune it. Remove other possible sources of anomalous vibrations from the table, such as fans or other mechanical devices.

***

## The table is really difficult/impossible to move manually

First, ensure that stepper motors are unlocked. This is down by going to the Klipper dashboard on `localhost` and either clicking the release stepper button or entering M84 in the Klipper command interface. If it still is very difficult to move, it is likely a mechanical issue. Try adjusting belt tension and adjusting wheel tightness.
