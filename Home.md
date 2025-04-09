
# Lab Report 10: Python and AI: Surrender your Data to our future AI Helpers

* Benjamin Lin
* Avis Chen

  04/16/2025

# Lab Summary



# Methods/Tests: 

_Objective: Familiarize yourself with the Arduino IDE and Red Board (Arduino UNO)._

This lab will require the following equipment:

•	A Computer running Arduino IDE, and Chrome Browser.

•	SparkFun Inventor’s kit

•	RedBoard

•	Ultrasonic sensor

•	Two motors

•	Motor Driver

•	Battery pack

## Part 1: PID Use

### Step 1) Install PID_v2 Library

Open ArduinoIDE and install the PID_v2 Library. This is found under Library Manager>Tools>ManageLibraries. Then search for PID_v2. Install the latest library which is developed by Brett Beauregard.

### Step 2) Modify Robot Code

Begin with a copy of your robot code from Lab8. Include the library with the following code

```c++
#include <PID_V2.h>;

double Kp, Ki, Kd;
double measurement, output, setpoint;

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); //Creates instance before the setup function is called
```

During this define your measurement, output, setpoint, Kp, Ki, and Kd as doubles. Additionally, initialize the PID object within setup using the functions below.

``` c++
void setup() {
    myPID.SetTunings(Kp, Ki, Kd); //Initializes the PID in the setup function
    myPID.SetMode(AUTOMATIC);

    // The rest of your setup (pins and motors) here.
}
```

Lastly, call myPID.Compute() at the start of loop(). Remove any code that relies on user input to function. Compile the code and address any errors that arise before moving on to the next part. 

``` c++
void loop() {
    distanceCheck(); //Sets measurement to the distance the sonic sensor is away from an obstacle

    //Calls PID in the loop function.
    myPID.Compute();  Changes the value of output based on Kp, Ki, Kd, measurement, and setpoint

    // The rest of your loop code here (print setpoint, measurement, and output to serialmonitor. Set motor speed)
}
```


## Part 2: Keep Your Distance

### Step 1) Map the PID output to motor speed

### Step 2) Tune the system

Modify Kp, Ki, and Kd until the robot is able to maintain a set distance from an object or wall. The method we used was to start with Ki and Kd set to zero and tune Kp in isolation. At this point Kp should be adjusted such that the robot begins to move at a reasonable speed when far away from the setpoint. If the robot drives in the opposite direction that it needs to, set the PID's mode of operation as "REVERSE" instead of "DIRECT" during declaration.

Next, set Ki to a fraction of what Kp is. Modify Ki as needed to minimize the error between the robot's set point and the position it stops moving at. With Ki implemented the robot should reach the setpoint but may oscillate around the setpoint before it comes to rest.

Last, introduce Kd at a similarly small fraction of Kp. Tweak Kp, Ki, and Kd in small increments as needed to minimize the amount of oscillations the robot performs around the setpoint. 

# Results: 



## Part 1:

| **Goal**                                                     | **Model** | **Prompt**                                                                 |
|--------------------------------------------------------------|-----------|---------------------------------------------------------------------------|
| Filter CSV to only relevant data                             | GPT-4     | Parse through the first row of this CSV file to find the following info… |
| Request Python code to perform filtering                     | GPT-4     | We need python code that will do this process                            |
| Plot filtered CSV data on a map                              | GPT-4     | Next, we need to use this filtered work to pinpoint each location on a map |
| Combine filtering and plotting into one script               | GPT-4     | Combine all the code into one so we are not saving filtered work and then pulling it |
| Handle missing module errors (e.g., pandas)                  | GPT-4     | `import pandas as pd` ModuleNotFoundError: No module named 'pandas'      |
| Add automatic package installation                           | GPT-4     | Can we add an if statement to install those if they are not already      |
| Fix `station.csv` FileNotFoundError                          | GPT-4     | FileNotFoundError: [Errno 2] No such file or directory: 'station.csv'    |
| Debug VS Code environment and module path issue              | GPT-4     | Debug the following error…                                               |
| Replace hardcoded filename with file selection dialog        | GPT-4     | Instead of auto sensing for the correct csv file, open a path selection prompt. Also, automatically open the map in browser |

## Part 2:

Our final tuning values for the robot's PID system were:

``` c++
double Kp = 55, Ki = 2.5, Kd = 0.2;
```

With these values the robot was able to stabilize near the setpoint within five seconds of being moved. The robot was able to reach the setpoint regardless of it started too close to or far away from the wall. 

The robot tended to overshoot by 1-2 cm and "wobble" around the setpoint before settling. Each wobble would be significantly smaller than the previous and the robot would settle after oscillating around the setpoint 3 times. An artist's recreation of this behavior is shown below.

![](https://github.com/bean-lin/BAE305-SP25-Lab9/blob/main/PIDResponseSketch.png)

_Figure 1. A sketch representing how the robot oscillated around the setpoint before settling._



# Discussion: 


## Discussion Question:





# Conclusion: 
