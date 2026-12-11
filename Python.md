# Chapter 3: Python Basics

## What is Python?
Python is a programming language that allows us to work with data and perform calculations. In Mini Project 3, I learned how to use Python and created a stock solution calculator as well as calculated descriptive statistics from a data file.

## Running Python Scripts
python3 script.py - Run a Python script in the terminal

Example: python3 stats_in_python.py data_file.txt

## Basic Functions
print() - Display text or results
input() - Ask the user to enter information
float() - Convert a value into a decimal number
int() - Convert a value into a whole number

## Basic Math in Python
+ Addition
- Subtraction
* Multiplication
/ Division
** Raise a number to a power

## Comparing Values
== Equal to
!= Not equal to
> Greater than
< Less than

## Loops
for - Go through each item in a list or file
while - Repeat code as long as a condition is true
while True - Keep running a loop until it is stopped
break - Exit a loop

## Handling Errors
try - Attempt to run a section of code
except ValueError - Handle errors such as when a user enters text instead of a number

Tip: We can use a while loop with try and except to keep asking the user for input until they enter a valid number.

## Working with Lists
numbers = [] - Create an empty list
append() - Add a value to a list
len() - Count how many items are in a list
sum() - Add all the numerical values in a list

Example: numbers.append(float(num))

## Opening and Reading Files
with open(raw_file, "r") as infile: - Open a file to read its contents
for line in infile: - Go through the file one line at a time
line.split("\t") - Separate values by tabs

## Parsing Columns
column_to_parse - Store the column number entered by the user

Example: num = line.split("\t")[column_to_parse]

Tip: Python starts counting at 0 instead of 1. This means the first column is 0, the second column is 1, and so on.

## Calculating Descriptive Statistics
len(numbers) - Count how many values are in the list
sum(numbers) - Add all the values together
sum(numbers) / len(numbers) - Calculate the average

Tip: Make sure the list contains valid numerical values before performing calculations.

## Applications in Bioinformatics

### Stock Solution Calculator
For my first script in Mini Project 3, I created a stock solution calculator that calculates how much of a chemical is needed to prepare a solution based on the information entered by the user. I used a similar approach to the cookie recipe converter we went over in class.

### Descriptive Statistics
For my second script, I created a program that reads a data file, asks the user which column they want to analyze and calculates descriptive statistics using the numerical values from that column.


## Calculating Maximum, Minimum, and Median

`max()` - Returns the largest value in a list.

`min()` - Returns the smallest value in a list.

`sort()` - Arranges values in a list from smallest to largest.

Example:

```python
numbers = [10, 20, 30, 40, 50]

maximum = max(numbers)
minimum = min(numbers)

numbers.sort()
count = len(numbers)
middle = count // 2

if count % 2 == 0:
    median = (numbers[middle - 1] + numbers[middle]) / 2
else:
    median = numbers[middle]

print("Maximum:", maximum)
print("Minimum:", minimum)
print("Median:", median)
```

The median is the middle value in a sorted list. If there is an even number of values, the median is the average of the two middle values.
## Calculating Variance and Standard Deviation

Variance measures how spread out numerical values are from the average.

`math.sqrt()` - Calculates the square root of a value.

Example:

```python
import math

numbers = [10, 20, 30, 40, 50]

sum_values = sum(numbers)
average_value = sum_values / len(numbers)

variance_raw_prep = []

for value in numbers:
    variance_raw_prep.append((value - average_value) ** 2)

variance_raw = sum(variance_raw_prep)
variance = variance_raw / len(numbers)
standard_deviation = math.sqrt(variance)

print("Variance:", variance)
print("Standard Deviation:", standard_deviation)
```

Standard deviation is calculated by taking the square root of the variance.
## Handling Nonnumerical Values and NaN Values

When parsing data files, some values may not be numerical. Error handling can be used to prevent these values from interrupting the program.

`except ValueError` - Handles values that cannot be converted into numbers.

`math.isnan()` - Checks whether a value is NaN.

`pass` - Allows the program to continue without performing an operation.

Example:

```python
import math

numbers = []

with open("data_file.txt", "r") as infile:
    for line in infile:
        num = line.split("\t")[0]

        try:
            value = float(num)

            if not math.isnan(value):
                numbers.append(value)

        except ValueError:
            pass

print(numbers)
```

This allows only valid numerical values from the first column to be stored in the list for further calculations.
