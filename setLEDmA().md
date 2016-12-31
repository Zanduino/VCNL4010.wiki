## SetLEDmA()

Proximity is measured with an IR transmitter and receiver on the VCNL4010. The range and accuracy of the proximity readings is dependent upon the power put into the IR transmitter but power consumption goes up as well. The default power is 20mA and can range from 0mA up to a maximum of 200mA in steps of 20mA. The value passed in as a parameter is rounded down to the closest valid value.

***

### Example:

    VCNL4010 Sensor();  // Instantiate class    
    ...    
    Sensor.setLEDmA(70);  // gets rounded down to a setting of 60mA
