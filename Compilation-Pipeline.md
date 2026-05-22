This page goes over the the execution flow, following code from [main.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/main.c).

# 1. Lexical Analysis

## Overview: 
This is the first phase in the compilation process. The source code is turned into meaningful units, referred to as "tokens". The character stream is read left to right, character by character, identifying keywords and identifiers while ignoring white space and comments. The processed tokens will then be passed to the next phase. 

## Implementation: 

### File References: 

- [array_list.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/array_list.h) / [array_list.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/array_list.c)

- [file_reader.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/file_reader.h) / [file_reader.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/file_reader.c)

- [token.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/token.h) / [token.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/token.c)

- [lexer.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/lexer.h) / [lexer.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/lexer.c)

### 1. Read Source Code.
In the main entry point, main.c, we start by reading the reading the source code in the .tmt file using file_reader.h. 

```c
//read tomat0 source code from file
char* file_contents = read_file("main.tmt");
```

### 2. Tokenize.
We then create a lexer which will tokenize those contents and place them into an array list. 

```c
//initalize the lexer with contents, tokenize and store all to a list
Lexer* my_lexer = init_lexer(file_contents);
List* tokens_list = tokenize_all(my_lexer);
```

### 3. Write and Deallocate Lexer. 
Tokens are then written to a CSV for debugging purposes, and freeing the memory for the lexer concludes this phase. 

```c
//write all the tokens to a file
FILE* tokens_file = fopen("output/tokens_output.txt", "w");
print_list(tokens_file, tokens_list, token_to_str);
fclose(tokens_file);

//free the lexer, it has done its job
free_lexer(my_lexer);
```

# 2. Syntactic Analysis + Semantic Analysis (Single Pass)

## Overview: 
This is the second phase in the compilation process. The generated list of tokens are assessed by a parser to determine the grammar of the statement, and an [abstract syntax tree](https://github.com/christiantomato/Tomat0-Compiler/wiki/AST-Structure) is generated to represent the logical structure of the source code. This is the _syntactic analysis_.

The parsing method used by the Tomat0 compiler processes tokens left to right, one at a time, and determines the grammar of statements using a _leftmost derivation_ [(LL(1) Parsing)](https://en.wikipedia.org/wiki/LL_parser). 

During parsing, the Tomat0 compiler will also perform _semantic analysis_. This is where we check if our statements actually have logical meaning. For example, checking to make sure a variable has been declared before its use. We check scopes and their respective symbol tables (which are implemented with a hash table) to implement this. 

High level languages usually do a semantic check after the syntactic analysis, but here we do it at the same time. An advantage here is that we save time, but this means that the Tomat0 language cannot do things like calling a function before it is declared. This is called a [Single Pass](https://www.geeksforgeeks.org/compiler-design/single-pass-two-pass-and-multi-pass-compilers/) compiler design. 

## Implementation: 
The Tomat0 Compiler implements this with a [Top Down Recursive Descent](https://en.wikipedia.org/wiki/Recursive_descent_parser) method.

### File References: 

- [ast_node.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/ast_node.h) / [ast_node.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/ast_node.c)

- [parser.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/parser.h) / [parser.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/parser.c)

- [scope.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/scope.h) / [scope.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/scope.c)

- [hash_table.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/hash_table.h) / [hash_table.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/hash_table.c)

- [symbol.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/symbol.h) / [symbol.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/symbol.c)

- [program.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/program.h) / [program.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/program.c)

### 1. Parse
After initializing the symbol table and the parser with the tokens, we call the parse method which returns the program representation, containing the ast root node and a list of scopes to deallocate later.

```c
//intialize the parser
Parser* my_parser = init_parser(tokens_list);

//parse everything and return the program representation, containing ast root and scopes list.
Program* program_representation = parser_parse(my_parser);
```

### 2. Write and Deallocate.
The ast representation and scope symbol tables are written to files for debugging purposes, and this phase is concluded by the freeing of the tokens list and the parser. 

```c
//write ast representation from root node and print all scope symbol tables to files
FILE* symbol_tables_file = fopen("output/tables_output.txt", "w");
FILE* ast_file = fopen("output/ast_output.txt", "w");
print_ast(ast_file, program_representation->root, 0);
print_list(symbol_tables_file, program_representation->scopes, scope_to_str);
fclose(ast_file);
fclose(symbol_tables_file);

//finally, free the tokens and parser now
free_list(tokens_list, free_token_wrapper);
free_parser(my_parser);
```

# ARM Code Generation

## Overview: 
This is the final phase of the compilation process. The abstract syntax tree is traversed in a single pass to emit ARM64 assembly instructions. This pass handles the full life cycle of execution: constructing and collapsing stack frames, managing variable storage, and computing values.

## Implementation: 

### File References: 

- [codegen_context.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/codegen_context.h) / [codegen_context.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/codegen_context.c)

- [register_manager.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/register_manager.h) / [register_manager.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/register_manager.c)

- [arm64_generation.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/arm64_generation.h) / [arm64_generation.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/arm64_generation.c)

### 1. Generate Assembly
File is opened and the code generation function is called, writing out the program. 

```c
//create the assembly file we will write to
FILE* assembly_file = fopen("output/generated_asm.s", "w");
//generate the assembly
generate_assembly(assembly_file, program_representation);
//close the file
fclose(assembly_file);
```

### 2. Assemble and execute
The assembly file is assembled by clang, and the binary is executed.
```c
//make an executable
system("clang output/generated_asm.s -o tomat0executable");
//move compiled Tomat0 file to output directory
system("mv tomat0executable output");
//execute
system("./output/tomat0executable");
```

### 3. Free memory
Finally, program memory is freed!
```c
//free the program
free_program(program_representation);
```

# The End
if u read this u are cool :D