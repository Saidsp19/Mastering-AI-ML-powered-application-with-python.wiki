# Variables
## Variables helps us to store key&value information that we would like to refer to its value throughout the program
```python 
name = "Michael"
age = 30

print(name, "is my name")
print(name, "is", age, "years old")
print(name, "likes to eat pizza")
print("This man's name is", name)



```
## Exercise:

### Is there a way that you can create more than one variable in one line of code ? Worth to search on web if this could be done!

### Answer:
```python
a, b, c = 1,2,3 # a will receive 1, b will receive 2, c will receive 3
#More examples:
print(a)
print(b)
print(c)

name, age = "Jim", 25
print(name)
print(age)
```
# Types and Conversions
## We can divide in any programming language some variable types into categories
```python 
#All types:
name = "John" #Strings - Characters that we want to create/store variables
age = 30 #Integers - Numbers without decimal point
temperature = 90.5 #Floating Numbers / Floats  - Numbers with decimal point
is_raining = False #Booleans - Describes a situation - True or False

#str() - Will convert to string
#int() - Will convert to integers
#float() - Will convert to floating numbers
#bool() - Will convert to booleans

#Temperature average program:
temperature1 = 95.5
temperature2 = 94.5
average = (temperature1 + temperature2) / 2
print(int(average))

#Concatenate digits program:
digit_one = 1
digit_two = 2
print(str(digit_one) + str(digit_two))

```# Input built in function
## Input built-in function allows to receive input from the user while the programs runs. Program won't resume till you put your input
```python 
#We always want to assign the input built-in function to a variable
answer = input("How is the weather today")
print("The weather today is ", answer)

#You can force your inputs to receive specific types of variables:
current_year = 2021
answer = int(input("What is your age?")) # We could use any built-in conversion function here we'd like
print("Your year of birth is", current_year - answer)



```
## Exercise:

###  Write a program that will receive three inputs, grade_one, grade_two, grade_three. Try to write a program that will print the average of the received three grades.

### Answer:
```python
#We need to force each input to be integers (float would also work)
grade_one = int(input("What is the first grade?"))
grade_two = int(input("What is the second grade?"))
grade_three = int(input("What is the third grade?"))

avg = (grade_one + grade_two + grade_three) / 3
print("Average is:", avg)
```
# Formatted Strings:
## Formatted Strings helps us to write human readable print sentences, by the possiblity to refer to our variables' values within the provided string

```python 
#We need to use f letter before opening the string quotes (single or double)
current_year = 2021
print("Current year is", current_year, ". Next year is", current_year + 1) # Bad Example
print(f"Current year is {current_year}. Next year is {current_year + 1}") # Good Example
```

## Exercise:

###  Insert those variables inside a formatted string, describe the print sentence the way you'd like
```python
favorite_language = "Python"
platform = "Youtube"
channel_name = "JSC"
```

### Answer:
```python
#We need to write some print lines starting with f letter before the single/double quotes
print(f"My favorite language now is {favorite_language}")
print(f"I learn about this language on {platform}")
print(f"The course I take now is on the channel of: {channel_name}")
```# Methods
## Different variable types are going to have their unique methods
```python 
#This is the name of our person:
name = "John doe"

#Say that we want this person to have the name spelled as it supposed to be: John Doe
#We can launch this method:

print(name.title()) # Will print John Doe

#We might think that once you launch this method on the variable, it will override it for the rest of the program

#BUT:
#Lets write this program now:

name_two = "John doe"
name_two.title()
print(name_two) # This line will STILL show: John doe

#Reason:
#Not all the methods out there, will affect the value of the variable that you apply the method on.

#To really override the value itself, we can launch this:

name_three = 'John doe'
name_three = name_three.title()
print(name_three) # This line will print John Doe
```# String Methods
## String has its unique methods to display them in different ways
```python 
#Here are some example you can try to execute:

#.title() - Will capitalize each word on the string
#.capitalize() - Will capitalize the first letter ONLY
#.upper() - Will turn all letters in uppercase
#.lower() - Will turn all lower in uppercase
name = "John doe"
print(f"Title: {name.title()}")
print(f"Capitalize: {name.capitalize()}")
print(f"Upper: {name.upper()}")
print(f"Lower: {name.lower()}")
```

## Exercise:

###  Is there a way to see how many characters we have inside a string ? Try to search for a way to do so.
```python
course_name = "JimShapedCoding" # We should find a python built-in function that will automatically count the characters, and give us back 15
```

### Answer:
```python
#len - A built-in function that will allow us to count the number of characters in a string. We will use the len built-in function as well in more complex variable types that we will learn in the future
course_name_length = len(course_name)
print(course_name_length) #Will return 15
```# Math Operators
## Most of the known arithmetic operations are available to use like in real life math
```python 
#type() - A built-in function that will give us back the
#type of a specific variable

# Addition - 3 + 2
# Subtraction - 3 + 2
# Division - 3 / 2 (Will return float)
# Division without Remainder - 3 // 2
# Multiply - 3 * 2
# Power - 3 ** 2
# Modulus - 3 % 2


action = 3 + 2 # Change the operation to what you want to test out
print(f'Result is: {action}')
```# Imports
## There are tons of external libraries in Python that you can use them by calling it's name using the built-in keyword import
```python 
import math

#For example, say that we want to perform some more complex
#Math operations, than we can go and import the math library
#And use its additional functionalities like that:
a = 8.2
b = math.floor(a)
c = math.ceil(a)
print(b)
print(c)

#Remember, there are some more ways that you can import
#Additional functionalities.
#You can refer to the specific function that you want to import
#FROM an external library

from math import ceil

#And then use it like:

d = 8.2
e = ceil(d)
print(e)

#But that approach is less common, since the
#Python will load the entire library anyway.
#We could think that importing specific function could improve
#the time run of our program, but this is not the case
```# Expressions
## Expressions will allow us to define different situations on our program, that will give us back the value of True or False
```python 
#Expressions usually are going to be described with at least one of the following operators

# ==    Equal
# !=    Not equal
# >	    Greater than
# <	    Less than
# >=    Greater than or equal to
# <=    Less than or equal to

# There are some more keyworded operators that we will look what they do in the future

print(5 == 5) #True
print(5 != 5) #False
print(5 > 5) #False
print(5 < 5) #False
print(5 >= 5) #True
print(5 <= 5) #True
```# If Statements
## If statement will allow you to decide whether if to execute a bunch of code, depending on a result of an expression you define.
```python 
#This Program print's descriptive message about how John did in the last exam.
#If grade is greater than 70, then he passed the exam
grade_john = 80
if grade_john > 70:
    print("Congratulation! You passed the exam.")
else:
    print("You failed the exam!")
#Each if statement will usually have an else statement, to cover the cases that python did not enter the if statement.

#Some exercise we done throughout the tutorial:

# Write a multi-line message
student_name = "john michael"
is_snowing = True

# Program should print a well written email
# If John should go to school today or not
# Solution:

if is_snowing:
    print(f"""
Hi {student_name.title()}.
You should not come to school today.
Thanks, school management.
""")

else:
    print(f"""
Hi {student_name.title()}.
Today the weather is fine, so please come to school.
Thanks, school management.
""")


#NOTE: multi-line strings could brim over the indentation although you are inside an if statement!
```# Else if Statements
## Sometimes we might want to extend our decision making when we create if statements. Else if could help us to create more conditions to decide what lines of code to execute
```python 
#You can change both those values to test the results of this program
is_snowing = True
is_raining = True
if is_snowing:
    print("It's extremely cold outside")
elif is_raining:
    print("It's not so cold outside")
else:
    print("It's not cold outside")

#If, Elif and Else are associated together.
#It is important to remember that Python will always look to enter one statement in one nested If statement.
```# Advanced If Statements
## Expressions could be merged with some special keywords like **and**, **or** and it could add more complexity to our If statements
```python 
#Those keywords are also known as Logical Operators:

#and  - True if both statements are true
#or	  - True if one of the statements is true
#not  - Reverses the result of the statement

is_snowing = True  #Change this to test the results
is_raining = False #Change this to test the results

is_hot = not is_snowing
is_cold = is_snowing or is_raining
both_snowing_and_raining = is_snowing and is_raining

print(f"Is Cold: {is_cold}")
print(f"Is Hot: {is_hot}")
print(f"Both Snowing And Raining: {both_snowing_and_raining}")



```
## Exercise:

### Write a Program that simulates registration to a website. You need to receive those 3 inputs:
 - Username
 - Password
 - Confirm Password

### Your Registration System must meet those requirements:
 - Username's length includes atleast 6 or more characters
 - Password matches the Confirm Password

### Suggestion: Write if statement that will include AND logical operator and show a nice print message if the given info is good (meets the requirements) or not good

### Answer:
```python
#We need to start with three inputs
username = input("What is your username?")
password = input("What is your password?")
confirm_password = input("Please confirm Password?")

first_requirement = len(username) >= 6 #If you remember, len is the built-in function to give the amount of characters in a given string
second_requirement = password == confirm_password

if first_requirement and second_requirement:
    print("Your account has been created!")
else:
    print("Something went wrong with the registration")

#There are more requirements that you can apply on this program, obviously, it wouldn't be nice to register users if they will provide in passwords with two characters.
#There are always tons of ways to improve any program!
```

# Lists
## Lists allow us to include multiple pieces of information under one variable name.
```python 
#Examples, with indexing:
people = ["Allen", "Michael", "John", "Ben"]
            #0        #1        #2      #3
            #-4       #-3       #-2     #-1

print(people[0]) # first index

print(people[0]) # second index

print(people[0]) # third index

print(people[0]) # fourth index

print(people[-1]) # first from right (last)

print(people[-2]) # second from right

print(people[-3]) # third from right

print(people[-4]) ## fourth from right


#Range indexing, pulling multiple elements
#[<start_index>:<end_index>]
print(people[0:2]) #pull indexes 0 and 1 (not 2 because the last number is always not included in end_index)
print(people[:2]) # pull every index till index number 2 (equal to example above, zero could be ommited)
print(people[1:]) #pull everything starting from index 1, (everything except zero)
```# List Methods
## In Lists, you could use a lot of methods to perform different actions on them.
```python 
#Examples:
people = ["Allen", "Michael", "John", "Ben"]
numbers = [7,5,1,9,2,21,19]
#append - Method to add an element to a list

#remove - Method to delete an element from a list
#             Argument as the element to delete

#pop    - Method to delete an element from a list
#             Argument as the index of element to delete

#sort - Will sort the list of elements
#           default sort for str - Alphabetically
#           default sort for int - low to high

people.append("Jim")
people.remove("Allen")
people.pop(0)
people.sort()
numbers.sort()
```# Python Name Picker Exercise
## Write a program that will pick a name from this list randomly
```python 
#The chosen name should be deleted from the list
#We might need to use external libraries for this program
#Print a formatted string that will show the chosen element

#Solution:
import random # We use this library to launch random actions


people = ["Allen", "Michael", "John", "Ben"]
chosen_person = random.choice(people) # Will pick one element from the given list
people.remove(chosen_person)
print(f'The chosen person is: {chosen_person}')
print(f'The length of people list: {len(people)}') # Just a line that proves the remove command worked
```# Tuples
## Tuples are the immutable version of Lists, Immutable means that once you declare the tuple, you are not allowed to change it's content any more
```python 
#Lists - []
#Tuples - ()

days = ("Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday")

#To store days of the week as a tuple is a great idea.
#Because it is obvious that the content does not need to be changed

#Indexing is supported

print(days[0]) # Monday
print(days[1]) # Tuesday
```# Dictionaries
## Dictionaries can allow us to store multiple key value pairs under one variable name
```python 
#Wrong practice:
friend_name = "Mike"
friend_age = 25
friend_gender = True
friend_weight = 64.5

#The better approach will be to create dictionary,
#Since the variables have something in common (Friend's attributes)
#And this could be noticed because we use a lot of times the prefix of friend when we create those variables

#We create dictionaries by using {} to variable assignment:

friend = {
#   "key" : "value"
    "name" : "Mike",
    "age" : 25,
    "is_male" : True,
    "weight" : 64.5
}
#See the value of some key:
print(friend["name"])
print(friend.get("name"))

#What will happen if we specify a non existing key ?
print(friend["is_female"]) # Will crash the program if you mismatched the key name
print(friend.get("is_female")) # Will try to find the key, and return the attached value, if does not find, will NOT crash your program, but will show - None

#This could be one more example for a dictionary:

number_to_letter = {
    1 : "a",
    2 : "b",
    3 : "c"
}
print(number_to_letter[1])
#It is important to understand that there is no MUST for the key to be a string, although the best practice would be to have your keys as strings usually, reasons:
#  Integers might be confusing with indexing (what we learned with lists)
#  It feels more descriptive and more human-readable when you have the key as string

#Like in our cell-phones, in Contacts, we don't attach phone numbers to names, we attach names to phone numbers, just a cleaner look.
```# Dictionary Methods
## There are a lot of dictionary will do different manipulations for you with the dictionaries that you work with
```python 
#   keys() - Will collect all the keys
#   values() - Will collect all the values
friend = {
    "name" : "Mike",
    "age" : 25,
    "is_male" : True,
    "weight" : 64.5
}
print(friend.keys())
print(friend.values())

#Those lines will return you a type of variable
#That it's name is dict_keys

#To make it more friendly, we can convert it to a list:

print(list(friend.keys()))
print(list(friend.values()))


#There are more useful methods that you can take a look in python official documentation


```
## Exercise:

### In the given dictionary that describes names - age, Write the following programs:
 - Part 1: Write a program that will check if your best friend (Mike) is inside this dictionary, if so give the value (age) that attached to this key
 - Part 2: Search for a dictionary method that will DELETE a key&value pair from a dictionary.And then, delete the first key&value pair from this dictionary

### HINT: You can use in operator, to check if element is inside a list, for example:
```python
check = "Jim" in ["Jim", "John"]
print(check) # Will give True!
#Given Dictionary:
friends = {
    "Jack" : 22,
    "Mike" : 31,
    "Paul" : 18,
    "Mark" : 33
}
```

### Answer:
```python
#First Part:
keys = list(friends.keys())
best_friend = "Mike"
if best_friend in keys:
    best_friend_age = friends["Mike"]
    print(f"{best_friend} is {best_friend_age} years old!")

#Second Part:
keys = list(friends.keys())
first_key = keys[0]
friends.pop(first_key)
#Verify if this one worked:
print(friends)
```

# Range Built-in Function
## Range built in function will allow us to generate list of numbers in a given range of numbers
```python 
#Use case:
#range(100) - will generate all INTEGERS from 0,99

#Now we might think here how did it knew to step by 1 each time ?

#This is it's default value.

#We can write more complex ranges by providing those three pieces of information in the following order:

#range(<start>, <stop>, <step>)


#Examples:
a = range(1,10,1) # 0 1 2 3 4 5 6 7 8 9

b = range(1,21,2) # 1 3 5 7 9 11 13 15 17 19

c = range(5,9,1) #  5 6 7 8

#We are curious why the number of <stop> always not included.

#Well, this is because the last number is ALWAYS not included, and we just have to remember it when we use this function

#If we really want to see their values in a given list, then we should convert the result to list, using list() built-in conversion method


print(list(a))
print(list(b))
print(list(c))
```# For Loops
## For loops allows to execute action circularly, depending on the variable type that you apply the for loop on
```python 
friends = ["Allen", "Ben", "John", "Michael"]
#With this approach, we print the information we want
#But this will require from us to edit our code if we will
#decide one day to add some more friends:

#print(f"{friends[0]} is my friend")
#print(f"{friends[1]} is my friend")
#print(f"{friends[2]} is my friend")
#print(f"{friends[3]} is my friend")

#For loops:
#A for loop is used for iterating over a sequence (in this case we have a list.)
#For loop template:

# for ____ in ______
#   new_var   iterable variable type   
for my_friend in friends:
    print(f"{my_friend} is my friend")


#An Exercise that we have done in the tutorial:

friends = ["Allen", "Ben", "John", "Michael", "Jim"]
best_friend = "Allen"
#Write a program that will check if our best_friend is in
#the friends list. If so, throw a special message.

#Solution 1:
if best_friend in friends:
    print(f"{best_friend} is in the list of friends!")

#Solution 2:
for friend in friends:
    if friend == best_friend:
        print(f"{best_friend} is inside the list!")
```# Debugging
## Debugging is the process of locating and eliminating problems within our code execution.
```python 
#Each IDE will have its own utilities to run programs in debugging mode.
#Debugging could be extremely useful because it gives us the ability to execute code line by line.
#And it gives us full control for the execution which could be helpful for complex programs.
friends = ["Allen", "Ben", "John", "Michael", "Jim"]
best_friend = "Allen"
#Write a program that will check if our best_friend is in
#the friends list. If so, throw a special message.

#Solution 2:
for friend in friends:
    if friend == best_friend:
        print(f"{best_friend} is inside the list!")


#How to debug with Pycharm?
#You can use the shortcut of SHIFT + F9 to debug.
#IMPORTANT: You should mark some line of code as a break point to initialize debug successfully.
```# Break Statement
## Break keywords are available to use within loops, to immediately getting out of a for loop execution
```python 
#We should use break keyword when we want to get out of the associated for loop,
#Usually we will do it to check some condition in each iteration, and once we hit true, then we will use break.
#This is useful to efficient our program, and to prevent from unnecessary executions

#Example:
friends = ["Allen", "Ben", "John", "Michael", "Jim"]
best_friend = "Allen"

#Write a program that will check if our best_friend is in
#the friends list. If so, throw a special message.

#Solution:
for friend in friends:
    if friend == best_friend:
        print(f"{best_friend} is inside the list!")
        break
    else:
        print(f"This is {friend}")

print("I am just a random line after the for loop")
```# Value Decrement and Increment
## Value decrement and increment is the process of reassigning a value to an existing variable name.
```python 
#Example:
age = 24
#Besides using:
age = age + 1
#We could use:
age += 1
#Or besides using
age = age - 1
#We could use
age -= 1

#An example we showed in the tutorial:
budget = 100
sandwich_price = 5

#Let's buy 20 sandwiches program!
#budget should decrease by 5 each time you print
#you bought a sandwich
for s in range(20):
    print("You bought a sandwich!")
    budget -= sandwich_price #Python Decrement
print(budget)

#You can also use increment like that:
#budget += 10 # Python Increment
```# While Loops
## We can use While loops to run some bunch of code till a condition changes after a while
```python 
#Example:
budget = 1000
sandwich_price = 5

while budget > 0:
    #Budget is currently greater than 0, it will remain like that, until we actually do something to prevent this from running forever within the while loop.
    #Usually we use while loops, it is important to have atleast one line of code that will affect the provided condition after the while keyword, otherwise, we will end up with having a endless loop
    print("You bought a sandwich!")

    budget -= sandwich_price #As you can notice here, we have a line that AFFECTS the budget's value.

print(budget)
```# While True
## We can use the while True to create programs that will run forever.
```python 
#We can also include break statements inside our while loops, to quit while loops
#when we'd like to
budget = 30
sandwich_price = 5

while True:
    print("You bought a sandwich!")
    budget -= sandwich_price
    if budget == 0:
        break

print(budget)
```# Iterable or Not Iterable
## In Python, there is a clear division between variable types that are iterable or non iterable
```python 
#Iterable - Means that you can run a for loop on it
#Non Iterable - Means that you can not run a for loop on it

num = 1 # Integer                           - Non Iterable
name = "Jim" # String                       - Iterable (On each character)
fl = 4.5 # Float                            - Non Iterable
is_male = True # Boolean                    - Non Iterable
friends = ['Allen', "Ben"] # List           - Iterable (On each element in list)
tpl = ('Allen', 'Ben') # Tuple              - Iterable (On each element in tuple)
info = {"name" : "Jim"} # Dictionary        - Iterable (On each key&value pair in dictionaries)

for r in info: #change the iterated value to test the others
    print(r)
```# Python Elevator Exercise
## Write a program that will simulate the way that an elevator works. More instuctions could be found in the file:
```python 
#We should receive an input always
#User may write a number or out
#If he writes number, we should write him you are on {number} floor
#If he writes out, we should stop execution

#Improvement:
#The building has 20 floors
while True:
    answer = input("Which floor you want me to take you?")
    if answer == "out":
        print("Exiting...")
        break
    else:
        answer_floor = int(answer)
        if answer_floor >= 0 and answer_floor <= 20:
            print(f"You are on floor number {answer}")
        else:
            print(f"I can not take you to {answer_floor}")

#Great addition you can apply, the program should write "You are already on this floor", if you give the same floor number like the latest input
```# Functions
## A function is a block of code which only runs when it is called.
```python 
#Lets write a special counting program
#You can CREATE a function by using the format:
#def <name>():
#<name> being the name that you'd like to give to your functions
def special_count():
    for i in range(1, 11, 1):
        print(f"Special count {i}")

#This is how you CALL to a function
special_count() #Call
special_count() #Call
special_count() #Call
```# Function Parameters
## Parameters will help us to accept additional piece of information to execute them
```python 
#We can pass in the info when we call the functions
#The values that are passed in as info when you call a function, called arguments
def special_count(stop_count):
    for i in range(1, stop_count + 1, 1):
        print(f"Special count {i}")

special_count(5)  # Count from 1 to 5
special_count(10) # Count from 1 to 10
special_count(20) # Count from 1 to 20

#Arguments could be passed in by providing the parameter name as well:
special_count(stop_count=5)  # Count from 1 to 5
special_count(stop_count=10) # Count from 1 to 10
special_count(stop_count=20) # Count from 1 to 20

#Multiple Parameters
def special_count(stop_count, step):
    for i in range(1, stop_count + 1, step):
        print(f"Special count {i}")

special_count(stop_count=5, step=1) # Count from 1 to 5
special_count(stop_count=10, step=2) # Count from 1 to 10 step 2
special_count(stop_count=20, step=1) # Count from 1 to 20


#Mandatory / Non Mandatory Parameters
def special_count(stop_count, step=1):
    #stop_count - Mandatory Param, does not have default value
    #step - NON Mandatory Param, it has a default value
    for i in range(1, stop_count + 1, step):
        print(f"Special count {i}")

special_count(stop_count=5) # Count from 1 to 5
special_count(stop_count=10, step=2) # Count from 1 to 10 step 2
special_count(stop_count=20) # Count from 1 to 20
```# Python Pythagoras Exercise
## Write a function that will accept three parameters, that will check if given combo of numbers apply the pythagoras theory (3,4,5 applies, because 3 ** 2 + 4 ** 2 = 5 ** 2)
```python 
#Print to the user if the given three numbers
#Apply the Pythagoras formula
# a ** 2 + b ** 2 = c ** 2
def is_pyth_triple(a, b, c):
    num_ab = a ** 2 + b ** 2
    num_c = c ** 2
    if num_ab == num_c:
        print(f"The combination of:{a},{b},{c} supports pyth law!")
    else:
        print(f"The combination of:{a},{b},{c} does not support pyth law!")

is_pyth_triple(3, 4, 5)
is_pyth_triple(5,6,7)
```# Return Statement
## Return keyword used to give value back at the end of your functions, therefore, you could assign your function CALLS to variables and use their values later
```python 
#Each Function in Python has to give some value back when it completes the execution
#This is designed for assigning the call's of the function to a variable
#And make some uses with this variable in the future

#This case is going to return nothing, because we did not use return keyword
def square_my_number(num):
    print(num ** 2)

result = square_my_number(num=4)
print(result)

#So it is equvielant to this:
def square_my_number(num):
    print(num ** 2)
    return None

result = square_my_number(num=4)
print(result)

#But we could decide that we want to store within the result variable the value of 16
#To achieve this, we could write a code like that:
def square_my_number(num):
    return num ** 2

result = square_my_number(num=4)
print(result)

#Important to remember, that return is a signal for being the last line that will
#execute within a function, so something like this is pointless:

def square_my_number(num):
    return num ** 2
    print("One more line to print please") # UNREACHABLE CODE!

result = square_my_number(num=4)
print(result)


```

## Exercise:

### Insert those variables inside a formatted string, describe the print sentence the way you'd like
```python
favorite_language = "Python"
platform = "Youtube"
channel_name = "JSC"
```

### Answer:
```python
#We need to write some print lines starting with f letter before the single/double quotes
print(f"My favorite language now is {favorite_language}")
print(f"I learn about this language on {platform}")
print(f"The course I take now is on the channel of: {channel_name}")
```
# Python Hide Credit Card Number Exercise
## Write a program that will behave like a stored credit card on the internet, first 12 digits hidden and the last 4 displayed
```python 
#Function should replace the first 12 digits
#Of the given number with *
#And display only the last 4 digits
#Final format: **** **** **** 3456


def hide_card(card_number):
    last_four_digits = card_number[-4:]
    return f'**** **** **** {last_four_digits}'

my_card = hide_card('1234567890123456')
print(my_card)


#Addition to a challenge:
#If we want to handle multiple credit cards in this function, what we can do?

def hide_cards(card_numbers):
    cards_list = [] # We create this empty list to fill in items throughout the for loop execution
    for card_number in card_numbers:
        last_four_digits = card_number[-4:] # This will bring the last_four_digits for each card_number
        formatted_credit_card = f"**** **** **** {last_four_digits}" # This will format the cred
        cards_list.append(formatted_credit_card)

    return cards_list

my_card = hide_cards(['1234567890123456','9876543210987654','1594789812345678'])
print(my_card)
```# Classes
## Classes are definitions/blueprints to a realistic information that you want to maintain through program execution, basically the way to create your customized variable type
```python 
#Those are the built-in variable types that we learned
#until this point

#Strings
#Integers
#Floating Numbers
#Booleans
#Lists
#Dictionaries
#Tuples

#What is so special with those variable types, it is the fact
#that they have their own methods.

#Now if one day we want to create our own variable type,
#this is something that we can do
#And the following are good candidates for variables types,
#that you might want to create:

#CreditCard - hide() show() pay()
#Person - talk() run() play()
#Car - drive() stop() park()

#We can create our own variable types, using Classes

class CreditCard:
    pass

name = "Jim" #Creating an instance of a string
my_card = CreditCard() #Creating an instance of a CreditCard

print(type(name)) #will print <class 'str'>
print(type(my_card)) #will print <class '__main__.CreditCard'


```# Instance Attributes
## Attributes are key value pairs that we can assign to any object (In our case, the object is an instance of a class)
```python 
#We can give different pieces of information to instances, that are going
#to be unique per instance

class CreditCard:
    pass

my_card = CreditCard()
my_card.number = "1234567890123456"
my_card.limit = 5000
my_card.company = "jsc"

c2 = CreditCard()
c2.number = "9876543210123456"
c2.limit = 1000
c2.company = "jsc2"

#And we could access their values by referring the same way that we created:

print(my_card.number)
print(my_card.limit)
print(my_card.company)

print(c2.number)
print(c2.limit)
print(c2.company)


```# Constructor / __init__()
## Constructor will help us to pass in unique info per instance when we initialize an instance
```python 
#In this Example, we create the instances of class successfully, with all the wanted attributes, but we have some problems:
#First, we need to provide hardcodedly the info about number, limit, company each time. It could have been nicer if we would have the class as a class that expects for these pieces of info, before we initialize an instance of it.
#Because, we could still create more instances, without really creating credit card numbers, which makes zero sense.

class CreditCard:
    pass

c1 = CreditCard()
c1.number = "1234567890123456"
c1.limit = 5000
c1.company = "JimCompany"

c2 = CreditCard()
c2.number = "9876543210123456"
c2.limit = 2500
c2.company = "JohnCompany"

c3 = CreditCard()
c3.number = "1234567899876543"
c3.limit = 1000
c3.company = "MikeCompany"


#We could launch an init method that will help us to handle what happens when an instance of a class is created, because it automatically gets called:
class CreditCard:
    def __init__(self):
        print("I am created!")

c1 = CreditCard() # Will print 'I am created'


#The self keyword is a parameter convention name that will refer always to the instance of the class

#Now we might want to initialize some attributes that are going to be unique per instance. This could be done like this:

class CreditCard:
    def __init__(self, number):
        self.number = number

c1 = CreditCard(number="1234567890123456")
c2 = CreditCard(number="1234567894567891")
c3 = CreditCard(number="9876543210123456")
c4 = CreditCard(number="1234567895645621")


print(c1.number)
print(c2.number)
print(c3.number)
print(c4.number)

#Exercise we have done in the tutorial
#Add 2 more instance attributes that must be launched when the instances are created

#Solution:

class CreditCard:
    def __init__(self, number, limit, company):
        self.number = number
        self.limit = limit
        self.company = company

# Add 2 more instance attributes to this class: limit, company

c1 = CreditCard(number="1234567890123456", limit=1000, company="JimCompany")
c2 = CreditCard(number="1234567894567891", limit=2500, company="JohnCompany")

print(c1.limit)
print(c1.company)
print(c2.limit)
print(c2.company)

#We could use mandatory, non mandatory parameters like we learned in function.
#NOTE: NON Mandatory parameters must come as the last parameter when you put in your parameters

#This is not valid:
def __init__(self, number, limit=2000, company):
    pass #throwing pass just for example

#This is valid:
def __init__(self, number, company, limit=2000):
    pass #throwing pass just for example
```# Instance Methods
## You can create various methods to execute on your instances of a class
```python 

```# Why self?
## Self is just a convention, the first parameter of an instance method could be named whatever you'd like to. But one param should be there and we will understand why.
```python 
#Let's say that we have this code right now:
class CreditCard:
    def __init__(self, number):
        self.number = number

    def hide():
        print("Hiding!")
        #self.number = f"**** **** **** {self.number[-4:]}"

c1 = CreditCard(number="1234567890123456")
c1.hide()

#As you can see, the hide() does not receive the self as a parameter.

#When we will execute that, we will receive:
#TypeError: hide() takes 0 positional arguments but 1 was given

#Positional Arguments stands for the amount of parameters,
#and what was given is an argument from the line c1.hide()

#So it means, that Python, in the background PASSES the instance itself as an argument to any method that it will execute
#So those two approaches are equivelant:
c1.hide()
CreditCard.hide(c1)

#And, to avoid passing the c1 always, we use the first approach

#Now that we understood why we have to ATLEAST provide one parameters, then, why self?
#Just a convention among all the python programmers, if you were to change this to any other word, this would work as well, but it is never necessary

```# Class and Instance Attributes
## Not only we can assign attributes that are unique per instance, but we can create attributes that are considered as global among all the instances of a class
```python 
#Class attribute is an attribute that is going to be global for the class only, usually we create those to have shared information among all the class instances
#Example:

class CreditCard:
    limit_raise_amount = 1.5 # That is a class attribute
    def __init__(self, number, limit):
        self.number = number
        self.limit = limit

#The way that we could access those kind of attributes:

print(CreditCard.limit_raise_amount) # will print 1.5

#However, we also can access those, from the instances.

c1 = CreditCard("9876543210123456", 1000)
print(c1.limit_raise_amount) # Will print 1.5

#The biggest question is, why the instance itself has an access to a class attibute ?

#It is because instances in Python search for its attributes values hierarchically
#First, it will look if it found the attribute in the instance level
#If it did not found it there, then it will grab the value from the Class.

#And so, running code like this:
print(c1.limit_raise_amount) # will print 1.5

#Remember, we said that the instance will look for the attributes value in the instance itself first, so this means that if we were to run such a code:

c2 = CreditCard("1234569876543210", limit=2000)
c2.limit_raise_amount = 2

#Then, this will give 2:
print(c2.limit_raise_amount)
#Reason: The instance found the value of limit_raise amount in the instance level, so it does not have to go up to the class level to bring it's value.

#Exercise we have done in the tutorial:

#Write a method for raise_limit, that will go ahead and raise the limit of the credit card to: self.limit * CreditCard.limit_raise_amount

#Solution:
#Create a method and name it raise_limit that will really
#raise the limit from what it is, by 50%

class CreditCard:
    limit_raise_amount = 1.5
    def __init__(self, number, limit):
        self.number = number
        self.limit = limit

    def hide(self):
        self.number = f"**** **** **** {self.number[-4:]}"

    def raise_limit(self):
        self.limit = CreditCard.limit_raise_amount * self.limit
        print(f"Congratulations! New limit has been set to {self.limit} for card number: {self.number}")

c1 = CreditCard(number="1234567890123456", limit=1000)
c1.raise_limit()
c2 = CreditCard(number="9876542310123456", limit=1000)
c2.raise_limit()


```# Final project of Python Crash Course by Jim Shaped Coding
## Developing the war (card game) with Python
```python 

# Game variables:
deck = 10 #Represents the amount of cards for each player
p_won_score = (deck / 2) + 1

class Player:
    def __init__(self, name):
        self.name = name
        self.points = 0
        self.cards = list(range(1, deck + 1, 1))

        random.shuffle(self.cards)

    def pick_card(self):
        picked_card = self.cards[0]
        self.cards.remove(picked_card)
        print(f"{self.name} card is {picked_card}")
        return picked_card

    def add_point(self):
        self.points += 1
        print(f"A point has been added to {self.name}")

    def is_game_over(self):
        return len(self.cards) == 0 or self.points == p_won_score

p1 = Player(name="Player 1")
p2 = Player(name="Player 2")

print("Game Starts...")
while True:
    input("Press Enter to pick a card!")
    p1_card = p1.pick_card()
    p2_card = p2.pick_card()
    if p1_card > p2_card:
        p1.add_point()
    elif p2_card > p1_card:
        p2.add_point()
    else:
        print("TIE!")

    if p1.is_game_over() or p2.is_game_over():
        print("Game Over!")
        if p1.points > p2.points:
            print(f"{p1.name} Wins!")
        elif p2.points > p1.points:
            print(f"{p2.name} Wins!")
        else:
            print("Score is TIE!")

        print(f"Final Score: {p1.points} - {p2.points}")
        break

    print(f"Score: {p1.points} - {p2.points}")

```
