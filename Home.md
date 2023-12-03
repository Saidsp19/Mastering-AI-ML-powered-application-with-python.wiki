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