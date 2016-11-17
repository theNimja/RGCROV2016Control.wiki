## Testing/Demonstrating the MPU 6050 Sensor Module

It is recommended that the module be tested by means of [this video](https://www.youtube.com/watch?v=Z1M1B_719nk).

However, here's a text version:

1. Connect the board as shown:
![](http://i.imgur.com/SQPQRQE.png)
Use a Breadboard of something, no need to solder.

2. Download [this](https://github.com/jrowberg/i2cdevlib/archive/master.zip) .zip, and extract the "I2CDev" and "MPU6050" files to your IDE's libraries folder. Run them and make sure they work.

3. Download [this](http://www.i2cdevlib.com/forums/topic/96-arduino-sketch-to-automatically-calculate-mpu6050-offsets/) sketch and use it to calibrate the Gyro. Leave it as horizontal as possible and wait. NOTE THE OFFSETS IT GIVES YOU.

4. Run the TeaPot Demo; you will need [this](https://processing.org/download/?processing) and [this](https://bitbucket.org/postspectacular/toxiclibs/downloads/toxiclibs-complete-0020.zip). Put the second .zip into the PROCESSING's libraries folder (in your documents\Processing\libraries), not the arduino one. Don't ask, I don't really get the ambiguous names either.
    * Uncomment the OUTPUT_TEAPOT line in the DMP6 sketch, and find the section with the offsets in it, and replace the defaults with those obtained from the calibration sketch.
    * Open the MPUTeapot 'sketch' in processing & run it, it will be located like this: C:\Program Files (x86)\Arduino\libraries\MPU6050\examples\MPU6050_DMP6\Processing\MPUTeapot\MPUTeapot.pde
    * You should have a plane thing now!

5. I don't really get how the MATLAB demo works, but if you get the first one working, then try to work it out from the video because it looks super duper useful and equally complicated.



