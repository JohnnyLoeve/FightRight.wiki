# Welcome to the FightRight wiki!

## Introduction
FightRight is an app using accelerometry to help athletes improve their performance. 
The first version of FightRight App, will be able to record your punch speed and save a top 10 of your best punches. 

## Source Code Notes

### Accelerometry
To gain accelerometer data from only the motion-inflicted changes the sensor service `TYPE_LINEAR_ACCELERATION` was used. 

Initialy the service `TYPE_ACCELEROMETER` was used however it created a problem with the data, due to show gravity's influence on the data. 

Read more here:  "https://developer.android.com/reference/android/hardware/SensorEvent.html"

### Punch Speed Threshold
The current punch speed threshold is set to 9 m/s. The threshold, makes sure no registration of lower speeds will be logged as a punch to the list of punches. 

The average punch speed of a human is around 11.5 m/s. The lowest punch speed found in a study was around 9 m/s, and is what we use as our threshold currently. 

Study: https://bjsm.bmj.com/content/39/10/710
