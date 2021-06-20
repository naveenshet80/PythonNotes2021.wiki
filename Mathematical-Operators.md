Mathematical Operators

* + sign is used either to concatenate string or used for adding two integers (6+3)
* - sign is used to subtract two integers (6-3)
* * sign is used for multiplication (6*3)
* / sign is used for division. Note the output is a floating number (6/3)
* ** sign is used for exponents (2**2)
* // Flow division is used for getting integer number
* value **+=1** (If you have to manipulate a value based on previous value you use this operator. You can use it for addition, subtraction, multiplication and division operators)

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


***

**F strings**

***
It is used when you want to print all the data types at once(instead of converting it into string).
The format is f"string{variable}
example:
Height =1.8934
Weight = 90
BMI = Overweight
print(f"Your height is{Height}, Your weight is {Weight} and based on your BMI score, you are {BMI}")
Output: Your height is  1.8034, Your weight is 90 and based on your BMI score, you are Overweight



***
Code Exercise 3:

***
* # 🚨 Don't change the code below 👇
* age = input("What is your current age?")
* # 🚨 Don't change the code above 👆

* #Write your code below this line 👇

* # Number of days in a Year is 365
* #Number of Weeks in a Year is 52
* #Number of months in a Year is 12

* days = 365
* weeks = 52
* months = 12
* maxyearstolive = 90
* remainingyears = maxyearstolive - int(age)
* #print(remainingyears)

* rem_d2liv = remainingyears*days
* rem_w2liv = remainingyears*weeks
* rem_m2liv = remainingyears*months

* print(f"You have {remainingyears} years to live,  {rem_d2liv} days to live,  {rem_w2liv} weeks to live,  {rem_m2liv} months to live till max of 90 years" )

***

**Result:**
* What is your current age?41
* You have 49 years to live,  17885 days to live,  2548 weeks to live,  588 months to live till max of 90 years

***
Code Excercise 3:

***
* #If the bill was 50.00, split between 5 people, with 12% tip. 
* #Each person should pay (150.00 / 5) * 1.12 = 33.6
* #Format the result to 2 decimal places = 33.60
* #Tip: There are 2 ways to round a number. You might have to do some Googling to solve this.💪
* #HINT 1: https://www.google.com/search?q=how+to+round+number+to+2+decimal+places+python&oq=how+to+round+number+to+2+decimal
* #HINT 2: https://www.kite.com/python/answers/how-to-limit-a-float-to-two-decimal-places-in-python
* print("Welcome to Tip Calculator")
* bill = float(input("Your total bill amount is ? $ "))
* tip = int(input("How much do you want to tip 10, 12, 15 ? "))
* people = int(input("How many people do you want this bill split into?"))

* totaltip = float(tip/100 +1)

* Fbill = bill * totaltip

* Split = float(Fbill) / people

* print(f"Your bill amount is ${bill}, you added a tip of {tip} percent, your total bill amount is ${Fbill:.2f},  you will be spliting the bill between {people}  people, you final bill to pay ${Split:.2f}")


***
Result:

***
#If the bill was $150.00, split between 5 people, with 12% tip. 
#Each person should pay (150.00 / 5) * 1.12 = 33.6
#Format the result to 2 decimal places = 33.60
#Tip: There are 2 ways to round a number. You might have to do some Googling to solve this.💪
#HINT 1: https://www.google.com/search?q=how+to+round+number+to+2+decimal+places+python&oq=how+to+round+number+to+2+decimal
#HINT 2: https://www.kite.com/python/answers/how-to-limit-a-float-to-two-decimal-places-in-python
print("Welcome to Tip Calculator")
bill = float(input("Your total bill amount is ? $ "))
tip = int(input("How much do you want to tip 10, 12, 15 ? "))
people = int(input("How many people do you want this bill split into?"))

totaltip = float(tip/100 +1)

Fbill = bill * totaltip

Split = float(Fbill) / people

print(f"Your bill amount is ${bill}, you added a tip of {tip} percent, your total bill amount is ${Fbill:.2f},  you will be spliting the bill between {people}  people, you final bill to pay ${Split:.2f}")