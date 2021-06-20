Mathematical Operators

* + sign is used either to concatenate string or used for adding two integers (6+3)
* - sign is used to subtract two integers (6-3)
* * sign is used for multiplication (6*3)
* / sign is used for division. Note the output is a floating number (6/3)
* ** sign is used for exponents (2**2)
* // Flow division is used for getting integer number

PEMDAS - It is an order of priority
P = Parentheses "()"
E = Exponents "**"
M = Multiplication "*"
D = Division "/"
A = Addition "+"
S = Subtraction "-"

***

## Code Exercise 2:
https://www.calculator.net/bmi-calculator.html

***

# 🚨 Don't change the code below 👇
height = input("enter your height in m: ")
weight = input("enter your weight in kg: ")
# 🚨 Don't change the code above 👆

#Write your code below this line 👇

#calculate height to meters

* H1 = float(height)**2
* W1= float(weight)

* BMI = W1 / H1
* #print(type (BMI))
* BMI1=int(BMI)
* print("Your BMI score is "+str(BMI1) +".")
* if BMI1 < 25:
*   print("You are normal")
* elif BMI1 > 30:
*   print("You are Obese")
* else:
*   print("Your are Overweight")

***

**Result:**
* enter your height in m: 1.8034 (Height = 5 feet and 11 inch = 1.8034 meters)
* enter your weight in kg: 90
* Your BMI score is 27.
* Your are Overweight
