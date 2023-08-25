# Coding Standards: (JavaScript)

## Naming Conventions:

### Variable Name: 
Variable name should in lower case. For multiple word variable the should in “lower_case_with_underscores”.

**Example:**

customer_first_name

my_name

for Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention).
Examples is_student = True

### Constants Name:

Constants are usually defined on a module level and written in all capital letters with underscores separating words. 

**Examples**

MAX_PRICE

TOTAL 

### Method Name:

Method name should in lower case. For multiple word variable the should in “lower_case_with_underscores”. 

**Example:**

function my_function():

….console.log("Hello from a function")

### Package and Module Names:

Package names are all lowerCamelCase. For example, my.exampleCode.deepSpace, but not my.examplecode.deepspace or my.example_code.deep_space.

### Class Name:

Class names should normally use the Pascal Casing convention.

**Example:**

class FirstClass:

….z = 9

### Exception Names:

Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

### Indentation:

Use 4 spaces per indentation level.

**Example:**

if (this_is_one_thing and 

….that_is_another_thing): 

….do_something() 