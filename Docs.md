Rather than docs, this page aims to talk about some things you probably didn't know you could do.

## DJIMotor Class
+ Name the motors. This becomes useful when debugging and checking DJIMotor warnings.
```C++
DJIMotor m_indexer(7, CANHandler::CANBUS_1, GIMBLY, "INDEXER");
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

WIP...
