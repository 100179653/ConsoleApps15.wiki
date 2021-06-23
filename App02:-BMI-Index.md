# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02Activity.png)
### UML Class Diagram (10 Marks)
![Class Diagram](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02Class.png)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App2Screen1.png)

![BMI Calculator](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02Screen2.png)    

### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*
#### Black Box Testing for Functionality     
![Black Box Testing Part 1](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT.png)

[Test 1/2](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB1%2B2.PNG)

[Test 3/4](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB3%2B4.PNG)

[Test 5](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB5.PNG)

[Test 6](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB6.PNG)

[Test 7](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB7.PNG)

[Test 8](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB8.PNG)

[Test 9](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB9.PNG)

[Test 10](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB10.PNG)

[Test 11](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB11.PNG)

[Test 12](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BB12.PNG)

#### Black Box Testing for Boundaries of the BMI 
![Black Box Testing Part 2](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBTPt2.png)

[Test 1](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT1.PNG)

[Test 2](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT2.PNG)

[Test 3](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT3.PNG)

[Test 4](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT4.PNG)

[Test 5](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT5.PNG)

[Test 6](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT6.PNG)

[Test 7](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT7.PNG)

[Test 8](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT8.PNG)

[Test 9](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT9.PNG)

[Test 10](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT10.PNG)

[Test 11](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT11.PNG)

[Test 12](https://github.com/100179653/ConsoleApps15/blob/master/Pictures/App02BBT12.PNG)

## Evaluation (20 Marks)

1. The program can only work using "metric" or "imperial" (without capitals)
2. The program does not do feet/centimetres for more precision
3. The program immediately ends after use
4. No option to try again, or back to start
5. There should be an option to ask you are part of the BAME group before entering info