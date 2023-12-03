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

```

# Input built in function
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
```