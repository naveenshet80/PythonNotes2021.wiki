Welcome to the PythonNotes2021 wiki!

Hello World!

Data Types
String -
Any character denoted within the "" is a String. You can use print command to display the string.
Pulling out a character from a string is called Subscripting. You can use [] to pull a character from a string. The number in-between the string determines which character you will be pulling out. The first char number will always start from 0.
Example: print("Hello"[1])
Output: e

Integer- 
Denotes whole number(Numbers without decimal places)

Float-
Any number with a decimal is called a Float number

Boolean-
Has only 2 possible value- "**T**rue" or "**F**alse"

Type() - Tells you what type of data type is entered
Typecasting - Converts integer into a string
Ex: num =len(input("What is your name? ")) 
    num_char = str(num)
    print ("You name has" +num_char+ "characters")

***

***


**Project 1:**
***

# 🚨 Don't change the code below 👇
two_digit_number = input("Type a two digit number: ")
# 🚨 Don't change the code above 👆

####################################
#Write your code below this line 👇
* FN = print(two_digit_number[0]) ** **Don't print the output. It will convert the output to NoneType** **
* print(type(FN)) 
* FN_S = two_digit_number[0]
* print(type(FN_S))

* SN = print(two_digit_number[1])
* print(type(SN))
* SN_S = two_digit_number[1]
* print(type(SN_S))

* Total = int(FN_S) + int(SN_S) 
* print("Your Total is "+ str(Total)) 

**Result:**
***

* Type a two digit number: 12
* 1
* <class 'NoneType'> ** ** Note: If you print the output then it will be None type** **
* <class 'str'>
* 2
* <class 'NoneType'>
* <class 'str'>
* Your Total is 3
***
