## setAmbientContinuous()

The VCNL4010 defaults to a mode where a measurement for the Ambient (and Proximity) needs to be triggered before readings are done. This function enables the continuous background measurement mode of the VCNL4010 where readings are  automatically performed rather than triggered manually. Setting the value to false reverts the system back to normal mode.
This mode is used when the VCNL4010 is used to trigger an interrupt when the Arduino goes to sleep and cannot manually request conversions to take place.

***

### Example:

    VCNL4010 Sensor();  // Instantiate class    
    ...    
    Sensor.setAmbientContinuous(true); // Automatically sample ambient using frequency and averaging settings
