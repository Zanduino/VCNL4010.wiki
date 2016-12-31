## SetProximityHz()

Proximity is measured with an IR transmitter and receiver on the VCNL4010. This function allows the scanning frequency to be adjusted from the default 1.95 measurements per second.  The values range from 1.95 to 250 per second and whatever value is entered is rounded down to one of the following discrete values:

<table>
<th>Binary Value</th><th>Hertz Rate</th>
  <tr><td>000</td><td>1.95 measurements/s (DEFAULT)</td></tr>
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

    VCNL4010 Sensor();  // Instantiate class    
    ...    
    Sensor.setProximityHz(230);  // gets rounded down to 125Hz
