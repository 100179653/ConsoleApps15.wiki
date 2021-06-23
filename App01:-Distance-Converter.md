# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.     
6. A Mobile Phone App version of the converter
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01Activity.png)
## Design: UML Class Diagram (10 Marks)

![App01 Class Diagram](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01Class.png)
This diagram was created in Visual Studio, but it is a feature that must be added during installation (Visual Studio Page).  The relationships (associations) must be added using the toolbox.  In doing that it adds more code to your classes.  Visual Paradigm is better.

## Console Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01Screen1.png)
![Screen Shot](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01Screen2.png)
![Screen Shot](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01Screen3.png)
## Unit Testing (24 Marks)
![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments | 
|:---:|-----|------|------|------|------|
| [01](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB1.PNG) | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| [02](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB2.PNG) | Miles to Feet | miles = 2.0 | 10560 | 10560 | ok |
| [03](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB3.PNG) | Miles to Feet | miles = 0.5 | 2640 | 2640 | ok |
| [04](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB4.PNG) | Miles to Feet | miles = 0.25 | 1320 | 1320 | ok |
| [05](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB5.PNG) | Metres to Miles | metres = 804.67 | 0.5 | 0.5 | ok |
| [06](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB6.PNG) | Metres to Miles | metres = 402.335 | 0.25 | 0.25 | ok |
| [07](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB7.PNG) | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | ok |
| [08](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB8.PNG) | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | ok |
| [09](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB9.PNG) | Feet to Metres | feet = 32.8084 | 10 | 10.1 | possibly need some less precision |
| [10](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB10.PNG) | Feet to Metres | feet = 65.6168 | 20 | 20.2 | same as number 9 |
| [11](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB11.PNG) | Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | ok |
| [12](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BB12.PNG) | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | ok |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------| 
| [01](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BBE1.PNG) | Invalid distance | miles = 1.0m | Error Message | Error | ok |
| [02](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BBE2.PNG) | Invalid unit | choice = 55 | Error Message | Error | ok |
| [03](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App01BBE3.PNG) | Invalid number | choice = "miles" | Error Message | Error | ok |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. The Program only has 3 choices
2. The program can only convert from one specific to another specific
3. There is no Webapps version
4. There could be Improved precision
5. The code could be more efficient 
