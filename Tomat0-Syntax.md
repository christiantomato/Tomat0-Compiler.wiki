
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
Use the type keyword followed by an identifier name and assignment. Identifier names must start with an alphabetical character, and can then be any alphanumeric combination. Identifiers must be unique in their _scope_, and can never be a keyword or function name. 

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

You can print any of the supported data types to the terminal using the keyword **print**. You can pass in _factors_ to print statements, but NOT _expressions_ (this is due to needing to resolve the print type to emit correct code, since different for integers and strings). 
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
You can conditionally execute a code block using the if keyword. An else statement is optional. 
```
if(x > 3) {
    ~ code to execute...

}
else {
    if(x < 10 or x < 5) {
        ~ nested if
    }
}
```

### While Loops
Very similar to if statements. Specify a condition and block to execute. Condition is checked first before execution.
```
while(not(x or y)) {
    ~ code to execute...
}
```

## Function Declarations and Calls
You can create a function which returns any of the 3 supported types, or a function that doesn't return anything. All parameter passing is done by value and you cannot pass by reference. 

### Declaring a Function
To declare a function, use the **func** keyword specified by an identifier and parameter list. Use keyword **yields** to specify return type (if any). If returning, use keyword **harvest** followed by the return value. 
```
func add(int x, int y) yields int {
    harvest x + y
}
```

### Calling a Function and Parameter Passing
To call a function, specify identifier name and parameters to use. 

Unfortunately, when calling a function you mustn't do so during an expression, as it clobbers currently used register values (bad implementation by me). To work around this, save any function call result to an intermediate before working with it. 
```
~ INVALID
int z = n * add(1, 2)

~ VALID
int temp = add(1, 2)
int z = n * temp
```

## Throw Tomato!
The **throw tomato** instruction is meant to be used like an exception throw. Use it to end runtime on any exceptions. 
```
if(grade < 0 or grade > 100) {
    print("not a valid mark")
    throw tomato
}
```

# The End
:D

