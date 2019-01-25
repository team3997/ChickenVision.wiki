Welcome to the ChickenVision wiki!

<h2>Requirements</h2>
<ul>
  <li>Raspberry Pi running <a href="https://wpilib.screenstepslive.com/s/currentCS/m/85074/l/1027241-using-the-raspberry-pi-for-frc">WPILib image</a> </li>
  <li>Bright, small (60mm), green LED Ring to surround camera (You can use different colors, but must change HSV Threshold)</li>
  <li>Microsoft Lifecam HD 3000 (You can use a different camera, but must update diagonal field of view <b><i>line 32</i></b>)</li>
  <li>(Optional) USB WiFi Adapter for Raspberry Pi. This allows Pi to wirelessly send stream over home network for testing </li> 
  <li> Camera mounted in horizontal center of robot. Code can be updated to support offsets, but I currently do not know how to do that</li>
  <li> For Windows: Download NI Driver Station or iTunes (not Microsoft App). This is to install mDNS provider </li>


<h2>Configuration</h2>
<h3>Things you may need to configure</h3>
<ul>
  <li>Exposure. You will need to adjust the exposure based on LED light ring. The lower you can set this value while still tracking vision targets, the better. Currently, for vision targets, it is set to 0. You can change this value on line 94, 132. Cargo tracking is set to use auto expose. </li>
  <li>HSV Threshold. Depending on LED ring and exposure level, may need to adjust HSV Threshold If using GRIP to find values:  Adjust HSV Sliders until targets are white
    <img src="https://cdn.discordapp.com/attachments/533795907448340480/538200460952338443/gripexample.png"/>
    When you find the correct HSV values, input them into <b><i>lines 175-181</i></b></li>

  <li>Resolution. Change this in <b>both</b> Web dashboard (address is frcvision.local) and in lines 51 & 52. </li>
  
</ul>
</ul>