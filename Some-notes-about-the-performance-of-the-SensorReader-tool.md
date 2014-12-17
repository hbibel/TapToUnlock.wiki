To evaluate the performance of the app we've tested it with several methods on a Nexus 4.

    Test case                      | runtime | samples | timestamp diff. | accelerometer | accelerometer
                                                                         | samples       | samples per s
    ----------------------------------------------------------------------------------------------------
    Writing to file, all sensors   | ca 1s   | 1180    | 1374572 ns      | 201           | 146
    Writing to file, all sensors   | ca 5s   | 4684    | 4942892 ns      | 802           | 162
    Writing to file, all sensors   | ca 30s  | 29074   | 30618316 ns     | 4997          | 163
    Writing to file, accelerometer | ca 1s   | 153     | 791596 ns       | 153           | 193
    Writing to file, accelerometer | ca 5s   | 1022    | 5161699 ns      | 1022          | 197
    Writing to file, accelerometer | ca 30s  | 5906    | 29973284 ns     | 5906          | 197

Conclusion: 

1. The [Android reference](http://developer.android.com/reference/android/hardware/SensorEvent.html) clearly states that the timestamps are given in nanoseconds. It seems that this is not the case and the timestamps actually are given in microseconds. Our worry about a performance issue now seems obsolete, since it was based on the great difference between the actual and expected timestamp differences.

2. For the accelerometer, if we only read the accelerometer, we get 200 samples per second, which matches the vendor indications. If we read all sensors, we get 17% less accelerometer samples. 

3. Initializing sensor reading seems to take several milliseconds

