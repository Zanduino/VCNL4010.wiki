## SetProximityHz([Hertz])

Proximity is measured with an IR transmitter and receiver on the VCNL4010. This function accepts an unsigned integer number representing the Hertz rate used to scan. The number entered is set to the closest actual internal setting which ranges from the default 1.95 measurements per second up to 250 measurements per second.  The following table lists the discrete values used by the VCNL4010:

<table align="center">
<th>Binary<br>Value</th><th>Measurement frequency</th>
  <tr><td>000</td><td><u>1.95 measurements/s</u></td></tr>
  <tr><td>001</td><td>3.90625 measurements/s</td></tr>
  <tr><td>010</td><td>7.8125 measurements/s</td></tr>
  <tr><td>011</td><td>16.625 measurements/s</td></tr>
  <tr><td>100</td><td>31.25 measurements/s</td></tr>
  <tr><td>101</td><td>62.5 measurements/s</td></tr>
  <tr><td>110</td><td>125 measurements/s</td></tr>
  <tr><td>111</td><td>250 measurements/s</td></tr>
</table>

***

### Example:

    VCNL4010 Sensor();          // Instantiate class    
    ...    
    while(!Sensor.begin());     // loop until initialized
    Sensor.setProximityHz(230); // gets rounded down to 125Hz