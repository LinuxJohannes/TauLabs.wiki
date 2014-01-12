**Name** | **Processor** | **Size** | **RC-Inputs** | **Outputs** | **Serial Ports**| **Sensor on board**| **external I2C/SPI**|**Link**
--- | --- | --- | --- | --- | --- | ---| ---| ---
[Quanton] (http://www.quantec-networks.de/shop/en/quanton/1/quanton-flight-control-rev.-1)|STM32F405 168MHz 1024K Flash 192k Ram|smal, 50x50mm board size, 45x45mm mikrokopter style mounting|1 PPM, 8 PWM|up to 16 x PWM output|up to 5 x uart, 2 x i2c, sbus, dsmx, mini usb, swd| MPU6000 3-axis accel and 3-axis gyro sensor, HMC5883L 3-axis compass,  MS5611 high precision barometer|no/no| -
[Sparky] (https://github.com/TauLabs/TauLabs/wiki/Sparky)|STM32F303CCT6 72MHz 256 Flash 32k Ram|small, ??x??mm|1 PPM, 0 PWM|10 PWM (2 switchable as ADC input) for Motors or Servos|2 (Flexiport, CAN)|1 x MPU9150(I2C)|no/no| -
[FlyingF3] (https://github.com/TauLabs/TauLabs/wiki/Creating-a-FlyingF3-from-scratch)|STM32F303VCT6 72MHz 256k Flash 48k Ram|big ?x?mm, draughtboard for connectors needed|1 PPM, 8 PWM|10 PWM|4|yes, L3GD20(SPI) 3-axis digital gyroscope, LSM303(I2C) 3D digital linear acceleration sensor and a 3D digital magnetic sensor|yes/yes|-
[FlyingF4] (https://github.com/TauLabs/TauLabs/wiki/Creating-a-FlyingF4-from-scratch)|STM32F407VGT6 168MHz 1024k Flash 192Ram|big! 97x66mm, draughtboard for sensors and connectors needed|1 PPM, 8 PWM|8 PWM|3|no|yes/yes| - 

