Rather than docs, this page aims to talk about some things you probably didn't know you could do.

## DJIMotor Class
+ Useful constants that you can access globally.
```C++
constexpr double M3508_GEAR_RATIO = 3591.0 / 187.0;
constexpr double M2006_GEAR_RATIO = 36.0;

constexpr int TICKS_REVOLUTION = 8192;
constexpr int TIMEOUT_MS = 400;
constexpr int CAN_HANDLER_NUMBER = 2;

constexpr int INT16_T_MAX = 32767;
constexpr int INT15_T_MAX = 16384;
```
+ Name the motors. This becomes useful when debugging and checking DJIMotor warnings.
```C++
DJIMotor m_indexer(7, CANHandler::CANBUS_1, GIMBLY, "INDEXER");
```
+ Turn off the (un)initialized warning. This warning spams the console when you have motors that are physically powered and connected through CAN on the robot, but do not have a DJIMotor object for them in the code. Often when testing you may only need to write enough code for a single motor you are working on, so in that case it is useful to remove this warning. This is strictly for testing, this variable must be set to `true` for deployment.
```C++ 

int main(){

    DJIMotor::s_setCANHandlers(&canHandler1, &canHandler2, false, false);
    DJIMotor::s_sendValues();
    DJIMotor::s_getFeedback();

    DJIMotor::initializedWarning = false;

    /*...*/
}

```
+ A lot of functions have a default `debug` parameter set to `false` which you can use to print debugging data.
+ Check if a motor is connected
```C++
if(m_indexer.isConnected()) {/*...*/}
```
+ Check if some motors are connected. 
```C++
DJIMotor *upperMotors[] = {&m_indexer, &m_yaw, &m_pitch};

while(DJIMotor::s_theseConnected(upperMotors, 3)) {/* do something */}            // no debugging
while(DJIMotor::s_theseConnected(upperMotors, 3, true)) {/* do something */}      // with debugging
```
+ Check if all motors are connected
```C++
while(DJIMotor::s_allConnected()) {/* do something */}                            // no debugging
while(DJIMotor::s_allConnected(true)) {/* do something */}                        // with debuging
```
For the latter two, you can pass an optional `debug` parameter to the static functions. If you do pass `true`, then, if there is any motor that is not connected, it will print out its one-based (starts at 1) canBus, its physical motor ID, and its name. It is important to note that this is strictly for debugging, since the functions are optimized with early return when we are NOT debugging.
+ We have a "smart" `s_calculateDeltaPhase(int target, int current, int max)` function that, considering a periodic domain (e.g., [0° 360°)), and given the target, current, and max "phase" it returns the smallest Δphase. Counterclockwise is positive, clockwise is negative.

e.g., let us say we have a target 45°, current 0°, and max 360°. In this case the function would simply output +45°. Now let us say we have a target 300°, current 0°, and max 360°. In this case the function would output -60°, since this is the smallest Δphase.

WIP...
