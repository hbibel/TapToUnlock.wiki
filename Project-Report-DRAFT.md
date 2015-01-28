<!-- At least 8 pages (max. 25 pages) -->

# Tap to Unlock
## Abstract
The goal of this project is to provide an alternative method to unlock an Android device by user identification based on the device's sensor data. The final product is an App that is able to detect patterns of taps on the device by time intervals between taps as well as the respective tap positions (front, back, top, button, left, right). When the unlock pattern has been tapped, the device screen turns on and the user does not have to draw a pattern or enter a password to unlock the device. The service that is detecting the tap patterns is designed in such a way that other apps can use it, too.

## The Team
|                | Valentin Sawadski          | Hannes Bibel                         |
|----------------|:--------------------------:|:------------------------------------:|
|                | photo                      | photo                                |
| Field of study | Computer science (Master)  | Computer science (Bachelor)          |
| Academic focus | Networking and IT security | Robotics and artificial intelligence |
| E-Mail         | valentin.sawadski@tum.de   | hannes.bibel@gmail.com               |
// TODO: I think we should include Roman here <!-- TODO -->
// TODO: Should we add project roles? <!-- TODO -->
// TODO: Think about more information to add, maybe interests beside computer science or whatever <!-- TODO -->

## Project Plan
How we initially planned the project, what tools we used ...

### Phase 0: Preparation and basic research
Planned timeframe: -

Actual timeframe: 2014-10-­27 - 2014-11-16

Our first step was supposed to be developing proof of concept Apps which would help us to develop our ideas, get familiar with the technology and show to people interested in the project that it could be done. We soon discovered that in order to be able to develop proof of concept Apps, some basic research had to be done. In this preparation phase, we gathered useful information about

* Sensor analysis
* Identification of human beings based on keystrokes etc.
* Android programming (The most experienced Android developer in the team was Hannes with ~1 month of experience before starting the practical course).

### Phase 1: Proof of Concept Apps
Planned timeframe: 2014-10-­27 -­ 2014-­11-­30

Actual timeframe: 2014-11-16 - 2014-12-27

For this phase, the project has been split into two elementary challenges which needed to be solved for the project to be a success. Independently from each other the following work items were done in parallel:

* A stand­alone tap analysis program has been written to solve the problem of recognizing pre-recorded tap patterns. The program has been written in Python because the availability of easy to use libraries for analysis and visualization like [matplotlib](http://matplotlib.org/).
* An App has been developed that is able to unlock an Android device. With this work we could familiarize the project team with the Android lock­screen security framework and explore unlocking methods on Android.

### Phase 2: Deliverable Implementation
Planned timeframe: 2014-12-­01 -­ 2015-­01-11

Actual timeframe: 2014-12-27 - 2015-01-28

Based on the results of the first phase the independent programs were merged. The python code was ported to Android and linked to the unlock App. The outcome of Phase 2 was a final release candidate.

### Phase 3: Project Documentation
Planned timeframe: 2015­-01-­12 -­ 2015-­01-­28

Actual timeframe 2015-01-20 - 2015-­01-28
In this phase the necessary documentation work for submitting our project to the TUM Praktikum has been be done. Except for critical hot­fixes no changes were made to the release candidate.

### Tools
* Version control: We used git as our version control system. All code has been uploaded to [GitHub](https://github.com/psycholold/TapToUnlock). This is also where most of the formal project-relevant communication took place.
* Development environment: [Android Studio](https://developer.android.com/tools/studio/index.html), the new default Android IDE by Google has been used over the entire course of the project.
* Data visualization: For visualization of different sensor recordings Pythons [matplotlib](http://matplotlib.org/) was used.


## Project Flow
Meetings, problems we encountered, ...

### Meetings:
#### 2014-11-06
##### Research question
We agreed that the goal of the project will be to answer the following two research questions:

* Can Android devices detect tapping rhythms which have to match pre-recorded rhythm in speed, force and position of the tapps on the device?
* Are the sensors sensitive enough to detect fine differences in the tapping e.g. if a different person is doing the tapping and not the one that recorded it in the first place?

Question 1 must be answered, question two should be answered if there is enough time at the end of the course.

##### Comments on the Project Idea Report
After personal discussion most of the remarks have been discarded. The ones that remain and should be addressed are

* The acceptance and error rate should be unambigously clarified.
* Besides the submission to the Google Play Store a alternative submission to the [F-Droid](https://f-droid.org/) repository should be considered.

#### 2014-12-11
##### Suitability of Sensors and Devices
After estimating the requirements and evaluating the resolution and frequency of the relevant sensors of several devices (Nexus 4, Nexus 7, Moto G, Samsung Note 2) we came to the conclusion that the sensors are accurate and fast enough for TapToUnlock. Furthermore, all participants agreed (Mr. Kruszelnicki suggested, that gravity will be factored out faster by the OS/driver, than Dalvik App) that only the hardware sensors for acceleration and rotation speed are relevant.
<!-- TODO: Add Screenshots or something
           Otherwise the point of the meeting is not clear to me -->

##### Evaluation of the SensorReader App
The SensorReader App is a tool to read out sensor data and prepare it for evaluation on a PC. The data transport happens either via TCP or by copying the data file from the device to PC via USB. For a more detailed description of the SensorReader App see below.

##### Evaluation of the gathered data
To evaluate the data on a PC, several python tools were suggested. Nothing was chosen as a final solution in this meeting.

#### 2015-01-12
##### Progress on pattern detection
As intended in the last meeting, Valentin implemented a pattern matching algorithm that is able to detect whether a tapping pattern matches a prerecorded pattern or not. In the meeting, he demonstrated this by recording a pattern on his phone, sending it to his laptop and running the analyzer tools over the recorded data. The taps he recorded were very clearly visible on the SensorPlot tool.
![S.O.S. tapping while walking](https://raw.githubusercontent.com/wiki/psycholold/TapToUnlock/img/SOS%20while%20walking.png)

Valentin also introduced the other participants to a paper called "[Taplogger: Inferring user inputs on smartphone touchscreens using on-board motion sensors.](https://github.com/psycholold/TapToUnlock/wiki/res/taplogger.pdf)" (Xu, Zhi, Kun Bai, and Sencun Zhu; Proceedings of the fifth ACM conference on Security and Privacy in Wireless and Mobile Networks. ACM, 2012) in which a statistical model how to get the position of a tap based ond acceleration and gyroscope readings was introduced. This approach seems to be suitable for TapToUnlock as well.

The participants of the meeting concluded that our minimal goal of detecting tapping patterns has been achieved. The detection and matching has to be improved and fine-tuned. Also, it has not been proven yet that user identification can be achieved. Thus, the question was raised whether to use the tapping pattern itself as a secret to unlock the device (similar to the gesture or a password) or if the device is able to identify the user (similar to face unlock).

##### Unlocking the phone
The second challenge was to unlock the phone from within an App. Hannes showed that the Android API only provides a function to show one single activity without unlocking the device. Unlocking the device from within an App is not intended.

A workaround to make the unlock from within an App possible is to move or rename the `/data/system/gesture.key` resp. `password.key`. When the Keyguard does not find these files, it accepts any gesture or password to unlock the device. Our App uses bash commands to rename these files, and gives them back their original name later (when the screen is turned off again). This is neither nice nor really a way to unlock the device, it just a workaround for our cause. Also, the device has to be rooted for the App to work.

A better way to achieve our goal is to add the unlock method to a custom ROM, but since we have no experience in that we decided not to do that, since it might be impossible to do until the project deadline.

Hannes also tried to access and manipulate the running Keyguard on the Android device, but he did not find a way to breach through the security system of Android, which prohibits that.

##### Deliverables
We determined the following deliverables until the due date:

* Project report
* Analysis of cryptographic properties of the "tapping-key-space" to get the order of magnitude of the space so that it can be compared to other unlock mechanisms
* Presentation
* An APK with the following properties:
 * The App can record a tapping pattern
 * The App listens to tappings in the background and can detect matches to the recorded pattern
 * When a matching tapping pattern was found, the device screen turns on and the device can be unlocked without entering a gesture or password
 * When no match was detected and the screen is switched on, the default unlock method (e.g. gesture) is required

### Problems we encountered
##### Lack of time or experience
Since none of the persons involved in the development of the App had any previous experience in Android development feasibility and the effort that was to be expected were completely unclear in the beginning of the project phase. A lot of effort was spent on finding out what actually is possible on an Android device.

##### Expectations vs. feasibility
Before phase 0 we proposed to identify a user by keystroke analysis or something similar. Some papers (references to which can be found in the idea report) indicated that this indeed is feasible. After phase 0 we decided to implement an authentification method instead of an identification method. Identification might be possible, but we saw no possibility for our team to develop such a complicated product within the given time constraints.

We also intended to find a way for our App to unlock an Android device. After doing some research on that matter we found that the Android API does not provide a way to unlock a device as this is not intended. The only way to bypass the Keyguard (the "unlock screen") is to breach through the security system of Android. As the reader can imagine, this is not trivial. What we found though was a dirty workaround (see section "Detailed Project Description").

## Project Description
Detailed description of the project (e.g. by using diagrams) <!-- TODO: -->

### Tap and Pattern detection
The Algorithm that detects taps monitors the [`LINEAR_ACCELERATION`](https://developer.android.com/reference/android/hardware/Sensor.html#TYPE_LINEAR_ACCELERATION) sensor for sudden changes in force. Therefore it checks if there is a peak in the square sum of the forces applied to the device: `x*x + y*y + z*z > f`. Checking the Square sum allows to detect forces applied to any side of the device. It is implemented in the [`TapDetector`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapDetector.java) class.

However this only matches our experience with recognising taps. More sophisticated algorithms might be able to detect taps with greater precision. Therefore the interaction of the [`TapDetector`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapDetector.java) with the outside world is encapsulated in an [`ITapDetector`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/ITapDetector.java) interface, allowing developers to easily extend tap detection by implementing their own detector.

The Detector will report detected taps to the [`TapPatternDetectorService`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorService.java) which construct a [`TapPattern`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPattern.java) from the tap timestamps and notifies its bound clients if they are subscribed to a matching pattern. As the name suggests the [`TapPatternDetectorService`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorService.java) is an Android Service which allows multiple clients to subscribe to the Tap Events through the use of the simple [`TapPatternDetectorClient`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorClient.java) class.

A Tap Pattern will be considered a match to a subscription if it fullfils the following criteria

1. It must have the same amount of taps as the reference
2. The overall duration of the pattern must be similar to the reference. Slight
   variations of up to 30% are considered okay as it is very hard for people to
   strictly stick to a fixed speed
3. The position of the taps within a pattern must closely math the position of
   the taps in the reference pattern. However to work with human tolerance
   deviations of up to 20% in the intervals between taps are considered okay

In order to Record patterns the [`TapPatternDetectorService`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorService.java) also allows to query all taps that happened within a certain period in the past using the [`requestRecentTaps`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorClient.java#L78) method of the [`TapPatternDetectorClient`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorClient.java).

In general the regular conversation between the [`TapPatternDetectorService`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorService.java) and a bound [`TapPatternDetectorClient`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorClient.java) looks like

```
Service                                         Client
   |                                               |
   |  requestRecentTaps(somePeriodInTheRecentPast) |
   | <-------------------------------------------- |
   |                                               |
   |                             recentTapPattern  |
   | --------------------------------------------> |
   |                                               |
   |  subscribeToPattern(somePattern)              |
   | <-------------------------------------------- |
   |                                               |
   |                          notify: somePattern  |
   | --------------------------------------------> |
   |                                               |
   |                          notify: somePattern  |
   | --------------------------------------------> |
   |                                               |
   |  unsubscribeFromPattern(somePattern)          |
   | <-------------------------------------------- |
   |
```

### Unlocking
The system App that holds the lockscreen is the Keyguard App. Until dismissed, it lays on top of all other apps. It can hold widgets like a clock widget or a camera widget. To access other apps, the user has to unlock the Keyguard. This is done either by entering a pattern, password or a PIN, or by using face unlock. The user can choose in the device settings which method is used to dismiss the Keyguard.

Until API level 13, it was possible to dismiss the Keyguard programatically by using the `KeyguardManager.KeyguardLock.disableKeyguard()` function. With newer versions of Android this is not possible any more. It now only is possible to show a single Activity without bypassing the Keyguard. This is done by adding the `FLAG_DISMISS_KEYGUARD` flag to the window. This of course is not what we want. We want to dismiss the Keyguard.

As there is no programatical way to dismiss the Keyguard, we used a workaround, sufficient for demonstration purposes. If pattern unlock is set as the default unlock method and the Keyguard does not find the file `/data/system/gesture.key` on the file system, it accepts any pattern the user draws. Furthermore, if the device is locked again and the screen is turned on later, if the file still is missing, the Keyguard does not even appear anymore. <!-- We don't know if this is a bug or a feature. --> If the file reappears in the specified location, the Keyguard works as usual. So, to "unlock" the device receiving the pattern, we simply rename the `gesture.key` file. Of course, the device should be locked again the next time we turn off the screen, so when receiving the system-wide `SCREEN_OFF` broadcast event, we give the `gesture.key` file back its original name. This procedure requires root privileges. <!--, so when starting the `MainActivity`, the App checks whether the device is rooted or not and informs the user by showing a `Toast`. -->

We are not really happy with that solution, since it is a dirty workaround. It is error-prone, since it does not fit into the Android programming model. Other processes can interfere with it, so it also is insecure. The desired way to implement our functionality is to create a Custom ROM or include the unlock method into a Custom ROM. This would exceed the workload for this practical course though.

### Security considerations when using taps as authentications keys
As always, estimations should be done of the pool where the key space is generated to ensure it is sufficiently large to withstand brute force attacks of a reasonable thread model. The following provides some key space estimation on how large the tapping key space is compared other key spaces.

#### Assumptions
For estimating the size of the key space the following assumptions where made:

##### Duration of the Tap Sequence
For a tap pattern to be useful it must not take the user longer than other
unlocking methods such as PIN code or drawing a pattern. The time it usually
takes to enter a PIN code on the phone is rather short.

The measurements perfomed showed that entering a 0-9 PIN code of length 4 takes
usually something around 2 seconds:
![Entering a PIN code](https://raw.githubusercontent.com/wiki/psycholold/TapToUnlock/img/PIN%20Entry%20Acelleration.png)

##### Tapping Speed
From our measurements, the maximum tapping speed when tapping a phone from
different sides is about 3.5 taps per second
![Tapping different sides](https://raw.githubusercontent.com/wiki/psycholold/TapToUnlock/img/Fast%20Tapping%20from%20all%20sides.png)

Of course staying on one side allows faster taps up to 10 taps per second when
using three fingers of a hand
![Tapping same sides](https://raw.githubusercontent.com/wiki/psycholold/TapToUnlock/img/Fast%20Tapping%20Staying%20on%20one%20Side.png)

Therefore the average tapping speed will be assumed to be 5 taps per second or
200 milliseconds.

##### Tapping Zones and distinguishable taps
There are four natural tapping zones on a device, the front, back, top, bottom
left and right device sides. Large sides like the device front an back can
furthermore be separated in a bottom and top half, thus leaving 6 different tap
zones: Top Half and Bottom Half of Front and Back, Top, Bottom, Left and Right
Device Side

If we assume a device can safely differentiate between light and strong taps the
total amount of differentiable taps will be 12.

#### Lower Bound for the Key Space size
A lower bound can be easily found if the model is restricted by the condition
that a tap can only happen at times `t0 + i * dTap` for

- `i` being a natural number including 0
- `t0` being the time of the first tap
- `dTap` being the minimum interval between two taps

The lower bound can be described by the following python model:

```
from math import *

def binom(n, i):
return factorial(n) / (factorial(i) * factorial(n - i))

combinations += binom(t/dTap, n - 2) * z ** n

print combinations
```

where

- `t`: Duration of the pattern
- `n`: The amount taps to be done
- `dTap`: Minimum interval between two taps on the device. Hence `t/dTap`
calculates the maximum amount of taps for a given tapping speed and tap
pattern duration
- `z`: Amount of "tap zones" on the device (e.g. Right side of screen)

The `- 2` is subtracted from the binomial since the timings of the first tap
(`t0`) and the last tap (`t`) is predefined already an thus only `n - 2` taps
can be distribute.

For `z` being 12 as assumed before this shows that tapping already provides a
larger key space as a 0-9 digit PIN code of length n whose combinations are only
`10 ** n`.

This implicitly assumes that the attacker knows the amount of taps and and the
total duration of the tap pattern. If the attacker only knows the total duration
`t` but not the amount of taps the key space rises to:

```
from math import *

def binom(n, i):
return factorial(n) / (factorial(i) * factorial(n - i))

combinations = 0
for i in range(1, n - 1):
combinations += binom(t/dTap, i) * z ** n

print combinations
```

At last, 62660372594688 different combinations are possible if the assumptions
from the top are entered as

```
t = 2000
dTap = 200
n = t/dTap # Maximum amount of taps that fit in two seconds
z = 12
```

This is significantly larger than the 10000 combinations of a 0-9 PIN code of
length 4.

## Requirements vs. implemented functionality
Table where we compare functions in our idea report to the ones implemented

| RID | Planned | Implemented function |
|----:|---------|----------------------|
| 1 | Identify users based on learned individual patterns of induced forces | Authenticate users by detecting recorded patterns. No learning. No individual identification. If any person knows the tap pattern, he can unlock the device. |
| 2 | Alternative password unlock | The user can always unlock his device as he is used to, by pressing the power button of his device and then draw his saved unlock pattern, password or use face unlock. |
| 3 | The App should work with an unrooted phone | A pattern can be recorded and recognized on an unrooted device. Unfortunately we have not found a way to unlock an unrooted App with a user-level App. |
| 4 | Learn the owner’s keystroke patterns over time | No learning. |
| 5 | The App must only access the sensors while the lock screen is visible to reduce battery consumption. | We discarded this requirement for now as it seems that there is no immediate need for it. |
| 6 | Support API level >= 19 | The App runs on API level 19 and higher. |
| 7 | The App should run on API level 8 | The API regarding unlock mechanisms changed a lot over the time. Supporting a wide range of API levels would be a lot of work. Roman also did not see a need for supporting old devices. Furthermore, the sensors of old devices are less performant, so the pattern recognition algorithm might be unreliable. |
| 8 | The false acceptance rate must be below 10% | This only makes sense when talking about individual user identification by using keystroke analysis. With our implemented functionality, you either tap the right pattern or not. There is no false acceptance rate. |
| 9 | The false rejection rate must be below 10% | See 8. |

The final product is much closer to the original idea proposed by Roman than the product proposed in the idea report.

## Tests
Testing has been done in two ways: Automated unit testing and manual user testing

### Automated Unit Testing
As recommended by the [Android Testing Fundamentals](https://developer.android.com/tools/testing/testing_android.html) page 5 Test cases containing in total 44 tests where written. The components of the App were tested for the following tests

- [`MainActivityTest`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/androidTest/java/com/abominableshrine/taptounlock/MainActivityTest.java): Tests if starting and stopping of service on button press is done correctly
- [`TapDetectorTest`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/androidTest/java/com/abominableshrine/taptounlock/TapDetectorTest.java): Tests if taps are being correctly recognized by the device. It will feed [pre-recorded Sensor events](https://github.com/psycholold/TapToUnlock/tree/develop/app/src/debug/res/raw) to the device and check against expected tap timings.
- [`TapPatternDetectorClientTest`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/androidTest/java/com/abominableshrine/taptounlock/TapPatternDetectorClientTest.java): Tests if the [`TapPatternDetectorClient`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorClient.java) correctly communicates with the [`TapPatternDetectorService`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorService.java) through a [Messenger](https://developer.android.com/guide/components/bound-services.html#Messenger).
- [`TapPatternDetectorServiceTest`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/androidTest/java/com/abominableshrine/taptounlock/TapPatternDetectorServiceTest.java): Tests a [`TapPatternDetectorService`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPatternDetectorService.java) to see if it manages subscriptions by sending it fake taps and checking its behaviour.
- [`TapPatternTest`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/androidTest/java/com/abominableshrine/taptounlock/TapPatternTest.java): Tests a [`TapPattern`](https://github.com/psycholold/TapToUnlock/blob/develop/app/src/main/java/com/abominableshrine/taptounlock/TapPattern.java) to se if it can be sent to service without losing information and if the match to check for similar patterns works.

### Manual User Testing
In addition to the automated Unit tests, manual user testing has been applied to test the unlocking and locking of the device as this requires root rights and we only had one physical device with root rights available.

Also this helped us to identify tapping patterns where the detection did not
work reliably wich we recorded and then added to the list of
[pre-recorded Sensor events](https://github.com/psycholold/TapToUnlock/tree/develop/app/src/debug/res/raw).

## Conclusion and possible future work
We have shown a working Tap to Unlock proof-of-concept App and the technological feasibility for implementing such a method on commodity devices. For various reasons though it is not possible to be distributed in form of an App. We recommend incorporating Tap to Unlock into the Android operating System as a Custom ROM.

Because we did not find a way to unlock a device without modifying the ROM, we designed the tap pattern detector service in a way that it easily can be used by other applications.

## Tutorial for end-users
1. Start the App. You will notice a text appearing on the bottom of the screen that tells you whether your device is rooted or not. If your device is not rooted, Tap to Unlock will not work.
2. Press "Start Service" to start the background service process that does the unlocking.
3. Press "Record Pattern" and follow the instructions to record an unlock pattern.
4. Tap to Unlock is ready now. Tap your unlock pattern when your device screen is turned off to turn it on. If you are prompted to enter your unlock pattern, just enter anything (for example, swipe from left to right).
5. If you turn on your device screen without tapping your unlock tap pattern, you still have to draw your unlock pattern.

## References
- [Taplogger: Inferring user inputs on smartphone touchscreens using on-board motion sensors.](https://github.com/psycholold/TapToUnlock/wiki/res/taplogger.pdf) (Xu, Zhi, Kun Bai, and Sencun Zhu; Proceedings of the fifth ACM conference on Security and Privacy in Wireless and Mobile Networks. ACM, 2012)
