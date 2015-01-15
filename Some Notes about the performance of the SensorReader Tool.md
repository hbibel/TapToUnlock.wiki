To evaluate the performance of the app we've tested it with several methods on a Nexus 4.

    Test case                      | runtime | samples | timestamp diff. | accelerometer | accelerometer
                                                                         | samples       | samples per s
    ----------------------------------------------------------------------------------------------------
    Writing to file, all sensors   | ca 1s   | 1180    | 1313536881 ns   | 201           | 153
    Writing to file, all sensors   | ca 5s   | 4684    | 4935282021 ns   | 802           | 162
    Writing to file, all sensors   | ca 30s  | 29074   | 30618315682 ns  | 4997          | 163
    Writing to file, accelerometer | ca 1s   | 153     | 791596064 ns    | 153           | 193
    Writing to file, accelerometer | ca 5s   | 1022    | 5156485777 ns   | 1022          | 198
    Writing to file, accelerometer | ca 30s  | 5906    | 29973284750 ns  | 5906          | 197

Conclusion: 

1. For the accelerometer, if we only read the accelerometer, we get approx. 200 samples per second, which matches the vendor indications. If we read all sensors, we get 17% less accelerometer samples. 

2. Initializing sensor reading seems to take several milliseconds

