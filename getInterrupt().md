## getInterrupt()

This function retrieves the values of the interrupt status register. If the returned unsigned integer is 0 then no interrupts are pending, any other value means that one or more interrupts are set. The values are set by bit position as follows:
<table>
<th>Bit</th><th>Value</th>
 <tr><td>0</td><td>High Threshold reached</td></tr>
 <tr><td>1</td><td>Low Threshold reached</td></tr>
 <tr><td>2</td><td>Ambient light reading ready</td></tr>
 <tr><td>3</td><td>Proximity reading ready</td></tr>
</table>

The interrupt settings remain until cleared using the [clearInterrupt()](https://github.com/SV-Zanshin/VCNL4010/wiki/clearInterrupt()) function.

***

### Example:

    VCNL4010 Sensor();                              // Instantiate class    
    ...    
    while (!Sensor.begin());                        // Initialize the VCNL4010
    uint8_t interruptFlags = Sensor.getInterrupt(); // Get values
    if(interruptFlags|B0001) Serial.print("High threshold set");
    if(interruptFlags|B0010) Serial.print("Low threshold set");
    if(interruptFlags|B0100) Serial.print("Ambient sample ready");
    if(interruptFlags|B1000) Serial.print("Proximity sample ready");
