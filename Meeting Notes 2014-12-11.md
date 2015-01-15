Time and location of the meeting: 11th of December, 2014 at Fraunhofer AISEC, Hochbrück

Participants: Roman Kruszelnicki, Valentin Sawadski, Hannes Bibel

# Suitability of Sensors and Devices
After estimating the requirements and evaluating the resolution and frequency of the relevant sensors of several devices (Nexus 4, Nexus 7, Moto G, Samsung Note 2) we came to the conclusion that the sensors are accurate and fast enough for TapToUnlock. Furthermore, all participants agreed (Mr. Kruszelnicki suggested, that gravity will be factored out faster by the OS/driver, than Dalvik app)  that only the hardware sensors for acceleration and rotation speed are relevant. When using the gyroscope, differentiation over the values might be necessary to get the rotational acceleration.

# Evaluation of the SensorReader app
The SensorReader app is a tool to read out sensor data and prepare it for evaluation on a PC. When trying to gather data from all sensors as fast as possible, we encountered a significant discrepancy in the expected and actual timestamps (the actual timestamps indicated that a measurement of 1 second only gave back data of 1 millisecond) when reading the sensors. We have not found the reason for the issues we encountered yet. To diagnose the problem the following approaches were suggested to find the bottleneck: 
- determine if the delay is the same when transferring the data via network or saving it on the device drive
- examine the CPU load
- examine the amount of gathered data and check if it matches the expectations

**NOTE**: We have found out that the problem actually was that we used the Windows 8.1 calculator, which cut off digits when we pasted the timestamps in it

# Evaluation of the gathered data
To evaluate the data on a PC, several python tools were suggested. Nothing was chosen as a final solution though. 

# Further Project Procedure
Mister Kruszelnicki suggested to add a README to the github project page. Also, we decided to keep him up-to-date on major project advances. The next meeting is scheduled on January 12th at 5 pm. Until then, the following progress should be achieved:
- Find a suitable signal analysis algorithm and use it to detect patterns
- Find suitable ways to unlock an Android phone and wake or unlock the phone on some significant sensor event