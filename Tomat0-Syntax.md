
# Complete Keywords List
The following words are reserved and cannot be used for identifier names.
- **int**: Data type.
- **string**: Data type.
- **bool**: Data type.
- **func**: Function declaration keyword.
- **print**: Print statement keyword.
- **if**: If statement keyword.
- **else**: Else statement keyword.
- **while**: While loop keyword.
- **true**: Keyword for true boolean value.
- **false**: Keyword for false boolean value.
- **is**: Denotes equality. 
- **yields**: Return type keyword.
- **harvest**: Return keyword.
- **sprout**: Entry point keyword.
- **tomato**: Keyword used in runtime stops.
- **throw**: Keyword for immediate runtime kill. 

# Complete Operators List
The following operators are supported.

Arithmetic Operators:
- '*': Multiplication
- '/': Division
- '+': Addition
- '-': Subtraction/Negate

Boolean Connectives:
- **not**: Negation
- **and**: Conjunction
- **or**: Disjunction

Relational Operators:
- '<': Less Than
- '>': Greater Than
- **equals**: Equality

# Syntax Rules
A guide on syntax rules with examples.

## Comments

You can write single line comments using the squiggly worm **~** called _tilda_.
```
~ this is a comment
```

## Data Types and Variable Declarations
There are currently 3 supported data types:
- **int** (integers)
- **string** (strings)
- **bool** (booleans)

### Declaring a Variable
Use the type keyword followed by an identifier name and assignment. Identifier names must start with an alphabetical character, and can then be any alphanumeric combination. 

```
~ VALID EXAMPLES:
int x1 = 1
string myGreeting = "hello"
bool empty = false

~ INVALID EXAMPLES:
int 10x = 3
string my_greeting = "hi"
bool is empty = true
```

### Integers and Booleans
Booleans are really just integers under the hood. You can assign booleans values with keywords **true** or **false**, or their corresponding integer representations, 1 and 0.
```
bool x = true
bool y = 1
```
You can also assign any expression to integer or boolean variables
```
int x = (3 * (2 - 45) + -(10 / 2))
bool y = not(x < 10 or x equals 5)
```

### Strings
There are no operations you can do with strings and they are immutable so they cannot be reassigned.
```
string msg = "hello world"
~ INVALID REASSIGNMENT:
msg = "goodbye world" 
```

## No Delimeters

Multiple line statements are not allowed. A result of this is that no delimeters (such as a semicolon in java or c) have to be used.
```
~ java, c, etc.
int x = 1; 

~ tomat0
int x = 1 
```

### Print Statements

You can print any of the supported data types to the terminal using the keyword **print**. You can pass in _factors_ to print statements, but NOT _expressions_. 

ex.
```
~ VALID EXAMPLES:
print("hello world") 
print(-x)
 
~ INVALID EXAMPLES:
print(x + 5)
print(10 < x)
```

### Main Function

The entry point is specified using the keyword **sprout** followed by a curly brace block. It must be concluded with the key phrase **harvest tomato** to signal the runtime end. 

ex.
```
~ entry point
sprout {
   print("hello, world!)

   ~ runtime end
   harvest tomato
} 
```

## Conditionals and Scope

### If Statements

### While Loops

## Function Declarations and Calls

### Declaring a Function
- Talk unique ID's.

### Calling a Function
- Talk limitation

## Throw Tomato!
