# VCNL4010 library<br>[![Build Status](https://travis-ci.org/SV-Zanshin/VCNL4010.svg?branch=master)](https://travis-ci.org/SV-Zanshin/VCNL4010) [![DOI](https://www.zenodo.org/badge/77754132.svg)](https://www.zenodo.org/badge/latestdoi/77754132) [![arduino-library-badge](https://www.ardu-badge.com/badge/VCNL4010.svg?)](https://www.ardu-badge.com/VCNL4010) [![Doxygen](https://github.com/SV-Zanshin/BME680/blob/master/Images/Doxygen-complete.svg)](https://sv-zanshin.github.io/VCNL4010/html/index.html)
<img src="https://github.com/SV-Zanshin/VCNL4010/blob/master/Images//VCNL4010_square.jpg" width="175" align="right"/> *Arduino* library for using the Vishay VCNL4010 sensor. The sensor is a fully integrated proximity and ambient light sensor with infrared emitter, I2C interface and interrupt function in a small package. It is available as a breakout
board from Adafruit at https://www.adafruit.com/product/466.  The VCNL4010 datasheet can be found at  http://www.vishay.com/docs/83462/vcnl4010.pdf.

## Ambient light sensing
The ambient light sensor (ALS) return a 16-bit value starting at close to 0 for no light and goes upwards as the light level increases.

## Proximity sensing
The proximity sensor has a range of approximately 200mm (2 cm, or 3/4 of an inch) and goes from 65536 when the closest reflector is touching the device to a value of around 2000 when nothing is being reflected in range.