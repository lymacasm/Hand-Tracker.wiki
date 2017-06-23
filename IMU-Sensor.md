# Sensor Description
The sensor we're using has a 3-axis accelerometer, a 3-axis gyroscope and a 3-axis magnetometer. The sensor is accessed via I2C. The IC is really made up of two components, the accelerometer and gyroscope (primary) and the magnetometer (secondary).
# Communicating with sensor
The sensor we're using uses I2C to communicate. The gyroscope and accelerometer are both on the main IC, and can be contacted using the 0x68 I2C address. To communicate with the magnetometer, which is a separate sensor on the IC, bypass mode must be enabled. When this is enabled, the magnetometer can be accessed using the 0x0C I2C address.
## Reading sensor output
The accelerometer & gyroscope sensors are accessed differently from the magnetometer sensor.
### Accelerometer and Gyroscope ###
Each of these sensors use 16-bit ADCs to store sensor output. To collect data, grab readings from each 8-bit sensor register at a time. The outputs are stored in two's complement, and in big endian format. The max range for each of the sensors can be configured in config registers, to predefined values. 
### Magnetometer ###
As mentioned before, this sensor is "external" to the others. It's ADCs can be configured in either 14-bit or 16-bit modes, stored in little endian with two's complement. Unlike the above sensors, the maximum value for the sensor output cannot be configured.  

Before reading sensor data, this sensor must first be put in "Continuous" mode, so that it will capture data, and then overwrite that data on a read operation. To read the data, first read the data in the data registers. After read is complete, we *must* read the Status 2 register, or else the data registers will not update with new data.
# Sensor Documentation Links
[IMU Eval Board](https://media.digikey.com/pdf/Data%20Sheets/Sparkfun%20PDFs/MPU-9250_HookupGuide_Web.pdf)  
[IMU Register Map](https://cdn.sparkfun.com/assets/learn_tutorials/5/5/0/MPU-9250-Register-Map.pdf)  
[IMU Datasheet](https://www.invensense.com/wp-content/uploads/2015/02/MPU-9250-Datasheet.pdf)  
[Magnetometer Datasheet](https://www.akm.com/akm/en/file/datasheet/AK8963C.pdf)
