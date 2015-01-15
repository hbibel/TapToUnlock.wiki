Time and location of the meeting: 11th of December, 2014 at Fraunhofer AISEC, Hochbrück

Participants: Roman Kruszelnicki, Valentin Sawadski, Hannes Bibel

## Progress on pattern detection
As intended in the [last meeting](Meeting Notes 2014 12 11), Valentin implemented a pattern matching algorithm that is able to detect whether a tapping pattern matches a prerecorded pattern or not. In the meeting, he demonstrated this by recording a pattern on his phone, sending it to his laptop and running the analyzer tools over the recorded data. The taps he recorded were very clearly visible on the SensorPlot tool.
![S.O.S. tapping while walking](https://raw.githubusercontent.com/wiki/psycholold/TapToUnlock/img/SOS%20while%20walking.png)

While the live demo, unusual false negatives were recorded. To improve the false
rejection rate of the tap-detection two tweaks should be applied
- Detection should be performed on the square sum of the vector elements
- Time Scaling should be applied on the detected tap patterns as we believe it is hard for a human user to keep the speed of the taps

Valentin also introduced the other participants to a paper called "[Taplogger: Inferring user inputs on smartphone touchscreens using on-board motion sensors.](https://github.com/psycholold/TapToUnlock/wiki/res/taplogger.pdf)" (Xu, Zhi, Kun Bai, and Sencun Zhu; Proceedings of the fifth ACM conference on Security and Privacy in Wireless and Mobile Networks. ACM, 2012). Which have shown a statistical model how to get the position of a tap based ond acceleration and gyroscope readings. This approach seems to be suitable for TapToUnlock as well.

The participants of the meeting concluded that our minimal goal of detecting tapping patterns has been achieved. The detection and matching has to be improved and fine-tuned. Also, it has not been proven yet that user identification can be achieved. Thus, the question was raised whether to use the tapping pattern itself as a secret to unlock the device (similar to the gesture or a password) or if the device is able to identify the user (similar to face unlock).

## Unlocking the phone
The second challenge was to unlock the phone from within an app. Hannes showed that the Android API only provides a function to show one single activity without unlocking the device. Unlocking the device from within an app is not intended.

A workaround to make the unlock from within an app possible is to move or rename the `/data/system/gesture.key` resp. `password.key`. When the [Keyguard](http://stackoverflow.com/questions/17689842/what-the-heck-is-the-keyguard-in-android) does not find these files, it accepts any gesture or password to unlock the device. Our app uses bash commands to rename these files, and gives them back their original name later (when the screen is turned off again). This is neither nice nor really a way to unlock the device, it just a workaround for our cause. Also, the device has to be rooted for the app to work.

A better way to achieve our goal is to add the unlock method to a custom ROM, but since we have no experience in that we decided not to do that, since it might be impossible to do until the project deadline.

Hannes also tried to access and manipulate the running Keyguard on the Android device, but he did not find a way to breach through the security system of Android, which prohibits that.

## Deliverables
We determined the following deliverables until the due date:
* Project report
 * Analyze cryptographic properties of the "tapping-key-space" to get the order of magnitude of the space so that it can be compared to other unlock mechanisms
* Presentation
* An APK with the following properties:
 * The app can record a tapping pattern
 * The app listens to tappings in the background and can detect matches to the recorded pattern
 * When a matching tapping pattern was found, the device screen turns on and the device can be unlocked without entering a gesture or password
 * When no match was detected and the screen is switched on, the default unlock method (e.g. gesture) is required
* All relevant resources should be added to the GitHub Wiki
