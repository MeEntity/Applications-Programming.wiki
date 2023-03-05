# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17.0 | 17.2 | Rounded up |
| 02 | Underweight max | height = 1.625, weight = 48.6 | BMI = 18.5 | 18.4 | Rounded down |
| 03 | Normal min | height = 1.625, weight = 48.8 | BMI = 18.5 | 18.5 | Works correctly |
| 04 | Normal max | height = 1.625, weight = 65.7 | BMI = 24.9 | 24.9 | Works correctly |
| 05 | Overweight min | height = 1.625, weight = 66 | BMI = 25.0 | 25 | Works correctly |
| 06 | Overweight max | height = 1.625, weight = 78.9 | BMI = 29.9 | 29.9 | Works correctly |
| 07 | Obese class 1 min | height = 1.625, weight = 79.2 | BMI = 30.0 | 30.0 | Works correctly |
| 08 | Obese class 1 max | height = 1.625, weight = 92.2 | BMI = 34.9 | 34.9 | Works correctly |
| 09 | Obese class 2 min | height = 1.625, weight = 92.4 | BMI = 35.0 | 35.0 | Works correctly |
| 10 | Obese class 2 max | height = 1.625, weight = 105.4 | BMI = 39.9 | 39.9 | Works correctly |
| 11 | Obese class 3 min | height = 1.625, weight = 105.6 | BMI = 40.0 | 40.0 | Works correctly |
| 12 | Obese class 3 max | height = 1.625, weight = 118.8 | BMI = 45.0 | 45.0 | Works correctly |
| 13 | Underweight min | feet = 5, inches = 4, stone = 7, pounds = 2.31 | BMI = 17.0 | 17.2 | Rounded up |
| 14 | Underweight max | feet = 5, inches = 4, stone = 7, pounds = 9.14 | BMI = 18.5 | 18.4 | Rounded down |
| 15 | Normal min | feet = 5, inches = 4, stone = 7, pounds = 9.59 | BMI = 18.5 | 18.5 | Works correctly |
| 16 | Normal max | feet = 5, inches = 4, stone = 10, pounds = 4.84 | BMI = 24.9 | 24.9 | Works correctly |
| 17 | Overweight min | feet = 5, inches = 4, stone = 10, pounds = 5.51 | BMI = 25.0 | 25 | Works correctly |
| 18 | Overweight max | feet = 5, inches = 4, stone = 12, pounds = 5.94 | BMI = 29.9 | 29.9 | Works correctly |
| 19 | Obese class 1 min | feet = 5, inches = 4, stone = 12, pounds = 6.61 | BMI = 30.0 | 30.0 | Works correctly |
| 20 | Obese class 1 max | feet = 5, inches = 4, stone = 14, pounds = 7.27 | BMI = 34.9 | 34.9 | Works correctly |
| 21 | Obese class 2 min | feet = 5, inches = 4, stone = 14, pounds = 7.71 | BMI = 35.0 | 35.0 | Works correctly |
| 22 | Obese class 2 max | feet = 5, inches = 4, stone = 16, pounds = 8.37 | BMI = 39.9 | 39.9 | Works correctly |
| 23 | Obese class 3 min | feet = 5, inches = 4, stone = 16, pounds = 8.81 | BMI = 40.0 | 40.0 | Works correctly |
| 24 | Obese class 3 max | feet = 5, inches = 4, stone = 18, pounds = 9.91 | BMI = 45.0 | 45.0 | Works correctly |



*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation