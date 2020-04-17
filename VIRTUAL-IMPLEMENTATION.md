## FLOW CHART
![](https://github.com/Q-Division-2019-2020-Even/Team-11/blob/master/Screenshot%20(8).png)


## BILL OF MATERIALS
![](https://github.com/Q-Division-2019-2020-Even/Team-11/blob/master/Screenshot%20(10).png)

## BATTERY SIZING AND MOTOR SIZING
## 1.DC MOTOR
Mass of shaft(m)=90*10^-3kg
Coefficient of friction between nylon rod acrylic sheet=0.1
Acceleration=980cm/sec^2=9.8m/sec^2
Radius of the shaft(r=0.8cm)
Factor of safety(f=1.5)
Force(F)=m*g*coefficient of friction
Therefore,Torque=0.1(90*10^-3)*(9.8*100)*(0.8)
Torque=7.086Nm
According to the table the rpm of motor is 15rpm

## 2.Servo motor-1
Mass(m)=20gm=0.02kg
Perpendicular distance (r)=15cm
Acceleration=980cm/sec^2=9.8m/sec^2
Factor of safety =1.5
Force(F)=mg=0.02980=19.6
Torque=Frf=19.6151.5=441kg-cm

## Servo motor-2
Mass=90gm
Perpendicular distance r=15cm
Acceleration=980cm/sec^2=9.8m/sec^2
Factor of safety =1.5
Force=mg=0.09980=8.2N
Torque=Frf=199.125kg-cm
Maximum current consumed by Dc motor=300mA
Maximum current consumed by Servo motor=200mA
Battery capacity=Maximum current consumption number of working hours=30013+20023=9001200=2100mAh
A battery of 12V required.
|Sl.no|Selected motor type|Torque(in kg)|RPM|current consumption|Voltage required|
|--|--|--|--|--|--|
|1.|Dc motor|7.08|15|388mA|12V|
|2.|Servo motor-1|441|-|170mA|5V|
|3.|Servo motor-2|199.125|-|120mA|10-12V|



## FUNCTIONAL SPECIFICATION
### function specifications:Thread winding machine
|Functions|Specifications|
|--|--|
|Hold the spool|The spool should be held perpendicularly to the base|
|Drag the thread|The DC motor located at the output should pull the threadsmoothly to wind|
|Wind the thread|Thread shoukd be winded upto 1m length|
|Guide the thread(Linear Motion)|The threadguide should move from 60 to 120 degree|
|Setting the length of thread|Set the length of the thread to be winded on display|
|Indicate process completion|LED blinks for 1 sec once the winding of thread is completed|
|Cutting the thread|The blade must be placed at an angle for efficient cutting|

## CIRCUIT DIAGRAM
![](https://github.com/Q-Division-2019-2020-Even/Team-11/blob/master/Screenshot%20(11).png)


#  3D MODELS
## SUBSYSTEMS
### UNIFORM WINDING MECHANISM
![](https://github.com/Q-Division-2019-2020-Even/Team-11/blob/master/Screenshot%20(13).png)

### CUTTING MECHANISM
![](https://github.com/Q-Division-2019-2020-Even/Team-11/blob/master/Screenshot%20(15).png)

### WINDING MECHANISM
![](https://github.com/Q-Division-2019-2020-Even/Team-11/blob/master/Screenshot%20(19).png)

### ASSEMBLY
![](https://github.com/Q-Division-2019-2020-Even/Team-11/blob/master/Screenshot%20(22).png)

## INTERFACE PERFORMANCE SPECIFICATION
### Subsystems Identified:
1.Uniform Threading Unit.

2.Spool Winding Unit.

3.Cutting Unit.

|Uniform Threading Unit|Spool Winding Unit|Cutting Unit|
|Material Interaction|Yes|...|
|Data Interaction|...|...|
|Spatial Interaction|Yes|...|

|Spool Winding Unit|Uniform Threading Unit|Cutting Unit|
|--|--|--|
|Material Interaction|Yes|Yes|
|Data Interaction|...|...|
|Spatial Interaction|Yes|Yes

|Cutting Unit|Spool Winding Unit|Uniform Threading Unit|
|--|--|--|
|Material Interaction|Yes|...|
|Data Interaction|...|...|
|Spatial Interaction|Yes|...|

|Uniform Threading Unit|Spool Winding Unit|Cutting Unit|
|--|--|--|
|Material Interaction|Material:silk of 2 mm thickness|...|
|Data Interaction|...|...|
|Spatial Interaction|Degrees of freedom=2 i.e for winding and another for fro motion|...|

|Spool Winding Unit|Uniform Threading Unit|Cutting Unit|
|--|--|--|
|Material Interaction|Material:silk of 2 mm thickness|Material:silk of 2 mm thickness|
|Data Interaction|...|...|
|Spatial Interaction|Degrees of freedom=2 i.e for winding and another for fro motion|Degrees of freedom=2 i.e for winding and another for fro motion|

|Cutting Unit|Spool Winding Unit|Uniform Threading Unit|
|--|--|--|
|Material Interaction|Material:silk of 2 mm thickness|...|
|Data Interaction|...|...|
|Spatial Interaction|Degrees of freedom=2 i.e for winding and another for fro motion|...|





