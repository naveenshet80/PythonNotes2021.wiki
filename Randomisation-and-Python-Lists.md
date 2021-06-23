Randomisation and Python Lists

Randomisation - Random
Deterministic- Predictable

Module:
Splitting the code up into individual module for specific functionality

List is a data structure (to organize and store the data)


***

## Code Exercise 9: Random Toss

***
#Write your code below this line 👇
#Hint: Remember to import the random module first. 🎲
#
* import random
* Toss = random.randint(1,2)
* if Toss==1:
*   print("Heads")
* else:
*   print("Tails")
***
**Result**
Heads
***
## Code Exercise 10: Random Bill Pay

***
import random

* # Split string method
* names_string = input("Give me everybody's names, separated by a comma. ")
* names = names_string.split(", ")
* # 🚨 Don't change the code above 👆
* #print(names)

* names_len = len(names)
* random_names = random.randint(0, names_len -1)
* print(names[random_names] +" will pay the bill for today")

***
**Result**

***
Give me everybody's names, separated by a comma. naina, shru, pratham, pradhaan
naina will pay the bill for today