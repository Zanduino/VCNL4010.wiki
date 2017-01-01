## SetProximityFreq([FreqKey])

Proximity is measured with an IR transmitter and receiver pair on the VCNL4010. This function allows the frequency of the IR square wave to be adjusted from among 5 discrete device values as follows:
<table align="center">
<th>Binary<br>Value</th><th>Frequency</th>
<tr><td>000</td><td><u>390.625 kHz</u></td></tr>
<tr><td>001</td><td>781.25 kHz</td></tr>
<tr><td>010</td><td>1.5625 MHz</td></tr>
<tr><td>011</td><td>3.125 MHz</td></tr>
</table>

***

### Example:

    VCNL4010 Sensor();          // Instantiate class    
    ...    
    while(!Sensor.begin());     // loop until initialized
    Sensor.setProximityFreq(2); // set frequency to 1.5625MHz
