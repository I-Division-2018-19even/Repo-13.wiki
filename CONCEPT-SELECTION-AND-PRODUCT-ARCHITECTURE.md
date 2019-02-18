# List of objectives identified
1. Accuracy
2. Affordability
3. Time
4. Portability
# Weights assigned to prioritized objectives
|Objectives|Weightage|
|----------|---------|
|Accuracy|9|
|Affordability|7|
|Time|6|
|Portability|5|
# PUGH Chart
|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Accuracy|9|++|Datum|-|+|
|Affordability|7|-|Datum|+++|++|
|Time|6|-|Datum|+|++|
|Portability|5|--|Datum|+|++|
|+ Score||18|0|32|45|
|- score||23|0|9|0|
|Total|27|-5|0|23|45|

BEST DESIGN-4
![DESIGN 4](https://user-images.githubusercontent.com/46933205/52914099-3980f700-32ea-11e9-853d-593f1e8b30d3.jpg)

# JUSTIFICATION
|Design no.|Objective|score|Justification|
|----------|---------|-----|-------------|
|1|Accuracy|18|As we are using sliders the movement is pre-defined and it draws accurate design|
||Affordability|-7|Because of expensive equipments/devices used in it|
||Time|-6|movement takes much time as it should move in both x and y direction|
||portability|-10|As the machine is equiped with heavy equipments and also wooden planks are used|
|3|Accuracy|-9|As we control through remote due to some external disturbance chance of error is little more|
||Affordabilty|21|As we are not using expensive devices in it|
||Time|6|As it is moving through wheel and controlled through remote it does not have to follow pre defined process|
||portability|5|since the size is small and we have not used heavy devices in it |
|4|Accurracy|9|As it is continuously rotating on fixed axis so accuracy is more|
||affordability|14|the cost of production is less to compare to other machine and we don't need any external case for it|
||time|12|As it is moving continuously the time taken is less compared to other machine|
||portability|10|As it is made up of less weight devices we can easily port the machine|

# Identify subsystems
1. Input system
2. Storage system
3. Execution system
4. Notification system 
### sub system 1
| |sub system 2|sub system 3|sub system 4|
|-|------------|------------|------------|
|Energy interaction|0|1|1|
|Data interaction|0|1|1|
|Material interaction|1|0|0|
|spatial interaction|1|0|0|

### sub system 2
| |sub system 1|sub system 3|sub system 4|
|-|------------|------------|------------|
|Energy interaction|0|0|0|
|Data interaction|0|0|0|
|Material interaction|1|1|0|
|spatial interaction|1|0|1|

### sub system 3
| |sub system 1|sub system 2|sub system 4|
|-|------------|------------|------------|
|Energy interaction|1|0|1|
|Data interaction|1|0|1|
|Material interaction|0|1|0|
|spatial interaction|0|0|0|
 
### sub system 4
| |sub system 1|sub system 2|sub system 3|
|-|------------|------------|------------|
|Energy interaction|1|0|1|
|Data interaction|1|0|1|
|Material interaction|0|0|0|
|spatial interaction|0|1|0|
# GLASS BOX CLUSTERING  
![Glass box clustering](https://user-images.githubusercontent.com/46937478/52914995-bb761d80-32f4-11e9-862a-a68e63b5f6bc.PNG)
# FUNCTIONAL TREE VS COMPONENT HIERARCHY
|S. no.|Function|Components|
|------|--------|----------|
|1|Energy input|Power supply|
|2|Storage unit|Container|
|3|Command to draw rangoli|Arduino|
|4|Movement|Stepper motor/DC motor|
|5|Controlling the nozzle|Servo motor|
|6|Notification|Buzzer/LED light|