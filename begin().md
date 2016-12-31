## begin()

This function initializes the VCNL4010 device and sets the default values for several attributes. It will return a boolean "true" or "false" depending on whether it can locate a device on the I2C pins.

The defaults are as follow:
<table>
 <th>Type</th>
 <th>Value</th>
 <th>Description</th>
 <tr>
  <td>Proximity Hertz</td>
  <td>2</td>
  <td>This is a the sampling rate in Hz for the proximity sensor. It can range from 2 to 250 and the values here are interpolated to the following valid internal ones:
<table>
<tr><td>000</td><td>1.95 measurements/s (DEFAULT)</td></tr>
<tr><td>001</td><td>3.90625 measurements/s</td></tr>
<tr><td>010</td><td>7.8125 measurements/s</td></tr>
<tr><td>011</td><td>16.625 measurements/s</td></tr>
<tr><td>100</td><td>31.25 measurements/s</td></tr>
<tr><td>101</td><td>62.5 measurements/s</td></tr>
<tr><td>110</td><td>125 measurements/s</td></tr>
<tr><td>111</td><td>250 measurements/s</td></tr>
</table>
</td></tr>

<tr><td>LED Strength</td><td>20</td><td>The output power of the infrared proximity sensor ranges from 0 (off) to 200 milliamps (max) in steps of 20, the default is 20.</td></tr>
<tr><td>Ambient light Sample Rate</td><td>2</td><td>The ambient light can be sampled from 2 to 10 times per second.</td></tr>
<tr><td>Ambient light Averaging Rate</td><td>2</td><td>The ambient light readings are averaged, from 1 to 32 times per actual output reading.</td></tr>
<tr><td>Proximity frequency</td><td>0</td><td>The proximity sensor frequency uses a square IR signal with the following 4 possible values:
<table>
<tr><td>000</td><td>390.625 kHz (DEFAULT)</td></tr>
<tr><td>001</td><td>781.25 kHz</td></tr>
<tr><td>010</td><td>1.5625 MHz</td></tr>
<tr><td>011</td><td>3.125 MHz</td></tr>
</table>
</td></tr>
<tr><td>Interrupt Settings</td><td>false</td><td>The device can trigger a "low" signal on an interrupt pin, for a new ambient reading, a new proximity reading, or if a given low/high threshold has been exceeded on either the ambient light or proximity sensor. This is turned off by default.</td></tr>
</table>

***

### Example:

    VCNL4010 Sensor();  // Instantiate class    
    ...    
    while (!Sensor.begin()) {                                        // Loop until sensor found
      Serial.println("Error, unable to find or identify VCNL4010."); // Show error message
      delay(5000);                                                   // Wait 5 seconds before retrying
    } // of if-then we can't initialize or find the device
