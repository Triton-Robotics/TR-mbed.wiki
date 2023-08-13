
While there is no strict coding style, this short guide aims to give you a few tips on how to make code easy to read, maintain, and refactor.
## Variables
+ Initialize variables the closest to the scope they will be used in
+ Reduce the need for typecasting by correctly declaring the type of a variable. When necessary, do not use C-style casting `(int) var`, `int(var)`, use C++ `static_cast` instead.
```C++
float error = 3.029;
int floorError = static_cast<int>(error);
```
+ Global variables should only be used for physical sensors and actuator `objects` e.g., motors, can busses, remote, etc.
+ `static` variables should be prepended with the `s_` prefix<br>
```C++
static int s_count;
```
+ variables that hold data representing time should be postpended with the `_s`, `_m`, `_u`,... suffixes.
```C++
unsigned long dt_s;          // seconds
unsigned long timeStart_m;   // milliseconds
unsigned long elapsed_u;     // microseconds
```
+ Create temporary local objects/variables when making several modifications to an array
```C++
// ✅✅✅

    if(s_motorsExist[canBus][canID_0 / 4][canID_0 % 4]){
        DJIMotor* motor = s_allMotors[canBus][canID_0 / 4][canID_0 % 4];

        motor -> motorData[ANGLE]        = (int16_t)(receivedBytes[0] << 8 | receivedBytes[1]);
        motor -> motorData[VELOCITY]     = (int16_t)(receivedBytes[2] << 8 | receivedBytes[3]);
        motor -> motorData[TORQUE]       = (int16_t)(receivedBytes[4] << 8 | receivedBytes[5]);
        motor -> motorData[TEMPERATURE]  = (int16_t) receivedBytes[6];

        if(debug)
            motor -> printAllMotorData();

        motor -> timeSinceLastFeedback = us_ticker_read() / 1000 - motor -> timeOfLastFeedback;
        motor -> timeOfLastFeedback = us_ticker_read() / 1000;

        if(motor -> motorData[TEMPERATURE] > 80)
            printf("[WARNING] YOU HAVE A MOTOR [0x%x] ATTACHED THAT IS %d DEGREES CELSIUS ON BUS [%d] ID [%d], \"%s\" \n", msgID, motor -> motorData[TEMPERATURE], canBus + 1, motor -> motorID_0 + 1, motor -> name.c_str());

    }
```

```C++
// ❌❌❌

    if(s_motorsExist[canBus][canID_0 / 4][canID_0 % 4]){
        s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> motorData[ANGLE]        = (int16_t)(receivedBytes[0] << 8 | receivedBytes[1]);
        s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> motorData[VELOCITY]     = (int16_t)(receivedBytes[2] << 8 | receivedBytes[3]);
        s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> motorData[TORQUE]       = (int16_t)(receivedBytes[4] << 8 | receivedBytes[5]);
        s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> motorData[TEMPERATURE]  = (int16_t) receivedBytes[6];

        if(feedbackDebug)
            s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> printAllMotorData();

        s_allMotors [canBus][canID_0 / 4][canID_0 % 4] -> timeSinceLastFeedback = us_ticker_read() / 1000 - s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> timeOfLastFeedback;
        s_allMotors [canBus][canID_0 / 4][canID_0 % 4] -> timeOfLastFeedback = us_ticker_read() / 1000;
        
        if(s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> motorData[TEMPERATURE] > 80)
            printf("[WARNING] YOU HAVE A MOTOR [0x%x] ATTACHED THAT IS %d DEGREES CELSIUS ON BUS [%d] ID [%d], \"%s\" \n", msgID, s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> motorData[TEMPERATURE], canBus + 1, s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> motorID_0 + 1, s_allMotors[canBus][canID_0 / 4][canID_0 % 4] -> name.c_str());

    }
```
<br>

## Functions
+ `static` variables should be prepended with the `s_` prefix<br>
```C++
static void s_getFeedback(){/* ... */}
```
+ Reduce the need for typecasting by correctly declaring the function signature, or, in the rare case different signatures are required, by overloading the function
+ Use `inline` for very short and often called functions and operator overloading
```C++
inline int operator>>(motorDataType data)                { return getData(data); }
inline void setSpeedPID(float kP, float kI, float kD)    { pidSpeed.setPID(kP, kI, kD); }
```
+ When needed, declare boolean debugging variables as default false parameters
```C++
int calculateDerivative(int error, int lastError, int dt_m, bool debug = false){

    if(debug) {
        printf("e: %i\n", error);
        printf("le: %i\n", lastError);
        printf("de: %i\n", error - lastError);
        printf("dt (ms): %i\n", dt_m);
    }
    return (error - lastError) / dt_m;
}

int main(){

    calculateDerivative(6, 5, 1000);
    calculateDerivative(6, 5, 1000, true);

    return 0;

}
```
<br>

## Classes vs Structs
When you only need to store data always use `struct`s. Only use classes when you need to store data and need member functions.


<br>
<br>
<br

For embedded setup go to [README](https://github.com/Triton-Robotics/TR-mbed/blob/main/README.md)

