### Example Code: 

```
~ global variables
int pi = 3
string greeting = "hello world"

~ function declaration
func calculate(int x) yields int {
    harvest x * 2 + 1
}

~ entry point
sprout {
    ~ do something
    int result = calculate(5)
    print(result)
    
    ~ end runtime
    harvest tomato
}
```

### Associated AST

```
NODE: AST_GLOBAL
	NODE: AST_VARIABLE_DECLARATION
	data_type = TYPE_INT
	variable_name = pi
	assignment = 
		NODE: AST_NUMBER
		value = 3
	NODE: AST_VARIABLE_DECLARATION
	data_type = TYPE_STRING
	variable_name = greeting
	assignment = 
		NODE: AST_STRING
		value = 'hello world'
	NODE: AST_FUNCTION_DECLARATION
	function_name = calculate
	parameters = 
		NODE: AST_PARAMETER
		parameter_type = TYPE_INT
		parameter_name = x
	return_type = TYPE_INT
	code_block: 
		NODE: AST_BLOCK
			NODE: AST_RETURN_STATEMENT
			return = 
				NODE: AST_BINARY_OPERATION
				left = 
					NODE: AST_BINARY_OPERATION
					left = 
						NODE: AST_VARIABLE
						variable_name = x
					right = 
						NODE: AST_NUMBER
						value = 2
					operator = *
				right = 
					NODE: AST_NUMBER
					value = 1
				operator = +
	NODE: AST_ENTRY_POINT
		NODE: AST_VARIABLE_DECLARATION
		data_type = TYPE_INT
		variable_name = result
		assignment = 
			NODE: AST_FUNCTION_CALL
			function_name = calculate
			parameter_values = 
				NODE: AST_NUMBER
				value = 5
		NODE: AST_PRINT_STATEMENT
		output = 
			NODE: AST_VARIABLE
			variable_name = result
		NODE: AST_RUNTIME_END

```