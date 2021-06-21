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

***
## Code Exercise 8:

***
* # 🚨 Don't change the code below 👇
* print("Welcome to the Love Calculator!")
* name1 = input("What is your name? \n")
* name2 = input("What is their name? \n")
* # 🚨 Don't change the code above 👆

* #Write your code below this line 👇

* lower_name1 = name1.lower()
* print(lower_name1)
* lower_name2 = name2.lower()
* print(lower_name2)
* concate_true = lower_name1+lower_name2
* t = int(concate_true.count("t"))
* r = int(concate_true.count("r"))
* u = int(concate_true.count("u"))
* e = int(concate_true.count("e"))
* count_true = (t + r + u + e)
* print(str(count_true))
* concate_love = lower_name1+lower_name2
* l = int(concate_love.count("l"))
* o = int(concate_love.count("o"))
* v = int(concate_love.count("v"))
* e = int(concate_love.count("e"))
* count_love = (l + o + v + e)
* print(str(count_love))

* combine = (str(count_true) + str(count_love))
* #print(type(combine))

* combine_val= int(combine)
* #print(type(combine_val))

* #For Love Scores **less than 10** or **greater than 90**, the message should be:
* #`"Your score is **x**, you go together like coke and mentos."` 

* #For Love Scores **between 40** and **50**, the message should be:
* #`"Your score is **y**, you are alright together."`

* #Otherwise, the message will just be their score. e.g.:

* #`"Your score is **z**."`

* if combine_val <10 or combine_val > 90:
*   print(f"Your score is {combine}, you go together like coke and mentos.")
* elif combine_val >40 and combine_val <50:
*   print(f"Your score is {combine}, you are alright together.")
* else:
*   print(f"Your score is {combine}.")

***
**Result**

***
Welcome to the Love Calculator!
What is your name? 
naveen
What is their name? 
shruthi
naveen
shruthi
5
3
Your score is 53.

***
## Code Exercise 9: https://ascii.co.uk/art

***
print('''

             ..ed$$$$$$$$$$$$$be      *F..
       ^   z$$$$$$$$$$$$$$$$$$$$$$$$$$$$
          $$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$.
         $$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$*e.
        4$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$be$$$$$$c
        4$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$L
        ^$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$
         ^*$$$$$$$$$$$$$$$$$$$$$$$$$$$F^*$$$$$$$$$%
           ^"$$$$$$$$$$$$$$$$$$$$$$$$$    "**$P*"  Gilo94'
             4$$$F"3$$$$       4$$$$
             d$$$$ 4$$$$       4$$$$                 Hippo
                                                     ^^^^^
''')
* print("Welcome to Treasure Island.")
* print("Your mission is to find the treasure.") 

* #https://www.draw.io/?*lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Treasure%20Island%20Conditional.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1oDe4ehjWZipYRsVfeAx2HyB7LCQ8_Fvi%26export%3Ddownload
* decision1 =input("Which way do you want to go? Left or Right? ")
* decision1a = decision1.lower()
* if decision1a =="left":
*   print("You survived!!. Choose your next steps carefully")
*   decision2=input(" You are at the river front. Do you wish to swin or wait for the boat ? ")
*   decision2a = decision2.lower()
*   if decision2a =="wait":
*     print("Congratulations, you survived. Choose next option to continue playing")
*     decision3 = input("Please choose your Box? Red, Yellow, Blue ? ")
*     decision3a = decision3.lower()
*     if decision3a =="red":
*       print("You Choose 'RED'. Great Choice. You Won!!!")
*     elif decision3a =="blue":
*       print("Oh No!. You chose 'BLUE'. You lost the game :(")
*     else:
*       print("You choose wrong color. You lost. Game Over :(")

*   else:
*     print("You choose to swim in a crocodile infested water. You lost. Better luck nect time")
* else:
*   print("You choose a wrong direction. Your game ends here. Good luck for the next game")

***
**Result**

***


             ..ed$$$$$$$$$$$$$be      *F..
       ^   z$$$$$$$$$$$$$$$$$$$$$$$$$$$$
          $$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$.
         $$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$*e.
        4$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$be$$$$$$c
        4$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$L
        ^$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$
         ^*$$$$$$$$$$$$$$$$$$$$$$$$$$$F^*$$$$$$$$$%
           ^"$$$$$$$$$$$$$$$$$$$$$$$$$    "**$P*"  Gilo94'
             4$$$F"3$$$$       4$$$$
             d$$$$ 4$$$$       4$$$$                 Hippo
                                                     ^^^^^

Welcome to Treasure Island.
Your mission is to find the treasure.
Which way do you want to go? Left or Right? left
You survived!!. Choose your next steps carefully
 You are at the river front. Do you wish to swin or wait for the boat ? wait
Congratulations, you survived. Choose next option to continue playing
Please choose your Box? Red, Yellow, Blue ? Red
You Choose 'RED'. Great Choice. You Won!!!

***


