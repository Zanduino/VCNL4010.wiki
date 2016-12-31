## SetProximityFreq()

Proximity is measured with an IR transmitter and receiver on the VCNL4010. This function allows the frequency of the IR square wave to be adjusted from among 5 values as follows:

<table>
<th>Binary Value</th><th>Frequency</th>
<tr><td>000</td><td>390.625 kHz (DEFAULT)</td></tr>
<tr><td>001</td><td>781.25 kHz</td></tr>
<tr><td>010</td><td>1.5625 MHz</td></tr>
<tr><td>011</td><td>3.125 MHz</td></tr>
</table>

***

### Example:

    VCNL4010 Sensor();  // Instantiate class    
    ...    
    Sensor.setProximityFreq(2);  // set frequency to 1.5625MHz
