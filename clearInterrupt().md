## clearInterrupt([BitSettings])

This function will clear the interrupt settings. If no parameter is specified then all flags are cleared, but it is possible to just clear specific values by bit position as follows:
<table>
<th>Bit</th><th>Value</th>
 <tr><td>0</td><td>High Threshold reached</td></tr>
 <tr><td>1</td><td>Low Threshold reached</td></tr>
 <tr><td>2</td><td>Ambient light reading ready</td></tr>
 <tr><td>3</td><td>Proximity reading ready</td></tr>
</table>

***

### Example:

    VCNL4010 Sensor();                              // Instantiate class    
    ...    
    while (!Sensor.begin());                        // Initialize the VCNL4010
    uint8_t interruptFlags = Sensor.getInterrupt(); // Get values
    if(interruptFlags) {
      Sensor.clearInterrupt(B0011); // clear only threshold values if set
    }