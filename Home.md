# Welcome to the Golang wiki!

Below are the initial level question for practice from ground level for Golang. I took them from Learn To Code Golang Tutorials.

# Hands-on exercise #1
Using the short declaration operator, ASSIGN these VALUES to VARIABLES with the IDENTIFIERS “x” and “y” and “z”
42
“James Bond”
true
Now print the values stored in those variables using 
a single print statement
multiple print statements

# Hands-on exercise #2
Use var to DECLARE three VARIABLES. The variables should have package level scope. Do not assign VALUES to the variables. Use the following IDENTIFIERS for the variables and make sure the variables are of the following TYPE (meaning they can store VALUES of that TYPE).
identifier “x” type int
identifier “y” type string
identifier “z” type bool
in func main
print out the values for each identifier
The compiler assigned values to the variables. What are these values called?

# Hands-on exercise #3
Using the code from the previous exercise,
At the package level scope, assign the following values to the three variables
for x assign 42
for y assign “James Bond”
for z assign true
in func main
use fmt.Sprintf to print all of the VALUES to one single string. ASSIGN the returned value of TYPE string using the short declaration operator to a VARIABLE with the IDENTIFIER “s”
print out the value stored by variable “s”


# Hands-on exercise #4
FYI - nice documentation and new terminology “underlying type”
https://golang.org/ref/spec#Types 
For this exercise
Create your own type. Have the underlying type be an int.
create a VARIABLE of your new TYPE with the IDENTIFIER “x” using the “VAR” keyword
in func main
print out the value of the variable “x”
print out the type of the variable “x”
assign 42 to the VARIABLE “x” using the “=” OPERATOR
print out the value of the variable “x”

# Hands-on exercise #5
Building on the code from the previous example
at the package level scope, using the “var” keyword, create a VARIABLE with the IDENTIFIER “y”. The variable should be of the UNDERLYING TYPE of your custom TYPE “x”
eg:

type hotdog int
var x hotdog
var y int

in func main
this should already be done
print out the value of the variable “x”
print out the type of the variable “x”
assign your own VALUE to the VARIABLE “x” using the “=” OPERATOR
print out the value of the variable “x”
now do this
now use CONVERSION to convert the TYPE of the VALUE stored in “x” to the UNDERLYING TYPE
then use the “=” operator to ASSIGN that value to “y”
print out the value stored in “y”
print out the type of “y”

# Hands-on exercise #6
https://docs.google.com/forms/d/e/1FAIpQLSfyN4xMJZPoz_2bVy-BXctXfb1a64n4deYF9jj6JLnhpwA3dw/viewform

# Hands-on exercise #7
Write a program that prints a number in decimal, binary, and hex

# Hands-on exercise #8
Using the following operators, write expressions and assign their values to variables:
g ==
h<=
i>=
j!=
k<
l>
Now print each of the variables. 

# Hands-on exercise #9
Create TYPED and UNTYPED constants. Print the values of the constants.

# Hands-on exercise #10
Write a program that 
assigns an int to a variable
prints that int in decimal, binary, and hex
shifts the bits of that int over 1 position to the left, and assigns that to a variable
prints that variable in decimal, binary, and hex

# Hands-on exercise #11
Create a variable of type string using a raw string literal. Print it.

# Hands-on exercise #12
Using iota, create 4 constants for the NEXT 4 years. Print the constant values.

# Hands-on exercise #13
https://docs.google.com/forms/d/e/1FAIpQLSfjhxXjo0r_OsVys58B1lVs35CLPpneVcjiEKTPsLuQs4mftA/viewform
