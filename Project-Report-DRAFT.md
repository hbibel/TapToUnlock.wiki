At least 8 pages (max. 25 pages)

# Tap to Unlock 
## Abstract 
The rough goal of this project is to provide an alternative method to unlock an Android device by user identification based on the device's sensor data. The final product is an app that is able to detect patterns of taps on the device by time intervals between taps as well as the respective tap positions (front, back, top, button, left, right). When the unlock pattern has been tapped, the device screen turns on and the user does not have to draw a pattern or enter a password to unlock the device. The service that is detecting the tap patterns is designed in such a way that other apps can use it, too.

## The Team 
|                | Valentin Sawadski          | Hannes Bibel                         |
|----------------|:--------------------------:|:------------------------------------:|
|                | photo                      | photo                                |
| Field of study | Computer science (Master)  | Computer science (Bachelor)          |
| Academic focus | Networking and IT security | Robotics and artificial intelligence |
| E-Mail         | valentin.sawadski@tum.de   | hannes.bibel@gmail.com               |
// TODO: I think we should include Roman here 
// TODO: Should we add project roles? 
// TODO: Think about more information to add, maybe interests beside computer science or whatever 

## Project Plan 
How we initially planned the project, what tools we used ...

### Phase 0: Preparation and basic research
Planned timeframe: -

Actual timeframe: 2014/10/­27 - 2014/11/16

Our first step was supposed to be developing proof of concept apps which would help us to develop our ideas, get familiar with the technology and show to people interested in the project that it could be done. We soon discovered that in order to be able to develop proof of concept apps, some basic research had to be done. In this preparation phase, we gathered useful information about 
* Sensor analysis 
* Identification of human beings based on keystrokes etc. 
* Android programming (The most experienced Android developer in the team was Hannes with ~1 month of experience before starting the practical course).

### Phase 1: Proof of Concept Apps
Planned timeframe: 2014/10/­27 -­ 2014/­11/­30

Actual timeframe: 2014/11/16 - 2014/12/27

For this phase, the project has been split into two elementary challenges which needed to be solved for the project to be a success. Independently from each other the following work items were done in parallel:
* A stand­alone keystroke analysis program has been written to solve the problem of authenticating a user based on tap patterns. The program has been written in Python because the Python framework provides easy-to-use libraries for analysis and visualization. 
* An app has been developed that is able to unlock an Android device. With this work we could familiarize the project team with the Android lock­screen security framework and explore unlocking methods on Android. 

### Phase 2: Deliverable Implementation
Planned timeframe: 2014/­12/­01 -­ 2015/­01/­11

Actual timeframe: 2014/12/27 - 2015/01/24

Based on the results of the first phase the independent programs were merged. The python code was ported to Android and linked to the unlock app. The outcome of Phase 2 was a final release candidate. 

### Phase 3: Project Documentation
Planned timeframe: 2015­/01/­12 -­ 2015/­01/­28

Actual timeframe 2015/01/20 - 2015/­01/­28
In this phase the necessary documentation work for submitting our project to the TUM Praktikum has been be done. Except for critical hot­fixes no changes were made to the release candidate. 

## Project Flow 
Meetings, problems we encountered, ...

Meetings:
### 2014/11/06
#### Research question
We agreed that the goal of the project will be to answer the following two research questions:
* Can Android devices detect tapping rhythms which have to match pre-recorded rhythm in speed, force and position of the tapps on the device?
* Are the sensors sensitive enough to detect fine differences in the tapping e.g. if a different person is doing the tapping and not the one that recorded it in the first place?

Question 1 must be answered, question two should be answered if there is enough time at the end of the course.

#### Comments on the Project Idea Report
After personal discussion most of the remarks have been discarded. The ones that remain and should be addressed are
* The acceptance and error rate should be unambigously clarified.
* Besides the submission to the Google Play Store a alternative submission to the F-Droid repository should be considered.

## Project Description 
Detailed description of the project (e.g. by using diagrams) 

## Planned vs. implemented functions 
Table where we compare functions in our idea report to the ones implemented

## Tests 
Test plan + results 

## Conclusion 

## Tutorial for end-users 
How to use the app 

## References 