Comparison Operators:
>
<
>=
<=
==  (Single equals sign is for assignment; Two equals sign is to check the value of left is equal to value of right)
=!
%   (Modulo will divide a number by another number and will return the reminder)


Nested if statement - If the condition is true then check another condition inside the if condition

***
## Code Exercise 5:

***
* print("Welcome to the rollercoaster!")
* height = int(input("What is your height in cm? "))
* bill =0

* if height >=120:
*   print("You can ride the rollercoster!!")
*   age =int(input("What is your age?"))
*   if age >=18:
*     bill =12
*   #  print("ride cost is 2")
*   elif age < 12:
*     bill =5
*   #  print("ride cost is ")
*   else:
*     bill =7
*   #  print("ride cost is ")

*   want_photo = input("Do you need a photo? Type 'Y' for Yes and 'N' for No ? ")
*   if want_photo == "Y":
*   #  print("photo cost is ")
*     bill+=3
*   print(f"Your final bill amount is ${bill}")


* else:
*   print("Sorry, You cant ride the rollercoaster")

***

****Result:

***
Welcome to the rollercoaster!
What is your height in cm? 120
You can ride the rollercoster!!
What is your age?16
Do you need a photo? Type 'Y' for Yes and 'N' for No ? Y
Your final bill amount is $10


***

## Code Exercise 6:

***

* # 🚨 Don't change the code below 👇
* year = int(input("Which year do you want to check? "))
* # 🚨 Don't change the code above 👆

* #Write your code below this line 👇
* if year % 4 ==0:
*   if year % 100 == 0:
*     if year % 400 == 0:
*       print("Its a Leap Year1")
*     else:
*       print("Its not a Leap Year1")
*   else:
*     print("Its a Leap year2")
* else:
*   print("Its not a Leapyear3")

***
****Result

***
Which year do you want to check? 2020
Its a Leap year2

***
## Code Exercise 7:

***
* # 🚨 Don't change the code below 👇
* print("Welcome to Python Pizza Deliveries!")
* size = input("What size pizza do you want? S, M, or L ")
* add_meat = input("Do you want meat? Y or N ")
* extra_cheese = input("Do you want extra cheese? Y or N ")
* # 🚨 Don't change the code above 👆

* #Write your code below this line 👇
* bill =0
* failure = False

* if size == "S":
*   bill =+ 15
*   print("The cost of Pizza is 5")

* elif size == "M":
*   bill =+ 20
*   print("The cost of Pizza is 0") 

* elif size =="L":
*   bill =+ 25
*   print("The cost of Pizza is 5")

* else:
*   print("Please choose the correct pizza size")
*   failure = True

* if failure == False:
*   if add_meat =="Y":
*     if size=="S":
*       bill+=2
*     elif size =="M" or "L":
*       bill+=3
*   else:
*     print("Please choose Y or N to make your correct choice")

*   print(f"You choose to go with extra meat")

*   if extra_cheese=="Y":
*     bill+=1
*     print(f"You choose to go with extra cheese")
*   else:
*     print("Please choose Y or N to make your correct choice")
*   print(f"Your final bill is ${bill}")

***
****Result

***
Welcome to Python Pizza Deliveries!
What size pizza do you want? S, M, or L L
Do you want meat? Y or N Y
Do you want extra cheese? Y or N Y
The cost of Pizza is $25
You choose to go with extra meat
You choose to go with extra cheese
Your final bill is $29

***
## Logical Operators:

***
AND Operators (Both A and B needs to be True else False)
OR Operators (A or B needs to be True. If both A and B are not true then the statement will be False)
NOT Operators ( Reverse the statement. A= 12 A>15 output= True)

