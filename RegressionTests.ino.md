*Arduino* sketch to perform basic regression tests on the the Vishay VCNL4010 sensor. 
<img src="https://github.com/Zanduino/VCNL4010/blob/master/Images/Micro_VCNL4010_bb.png" width="100%"/> 
## Compatibility
No special processor-dependent calls are used and thus this sketch should run on any of the Arduino systems. The serial port speed defaults to 115200 baud.

## Function
The VCNL4010 is initialised in the setup() method and then the library functions are called and checked against expected values. This is not really an example program, but is used when making changes to the library to ensure that no regression errors have been introduced.