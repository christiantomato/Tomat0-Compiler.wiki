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

### 3. Deallocate Lexer. 
Tokens are then written to a CSV for debugging purposes, and freeing the memory for the lexer concludes this phase. 

```c
//write all the tokens to a file
FILE* tokens_file = fopen("output/tokens_output.csv", "w");
print_list(tokens_file, tokens_list, token_to_str);
fclose(tokens_file);

//free the lexer, it has done its job
free_lexer(my_lexer);
```

# 2. Syntactic Analysis

## Overview: 
This is the second phase in the compilation process. The generated list of tokens are assessed by a parser to determine the grammar of the statement, and an [abstract syntax tree](https://github.com/christiantomato/Tomat0-Compiler/wiki/AST-Structure) is generated to represent the logical structure of the source code. 

The parsing method used by the Tomat0 compiler processes tokens left to right, one at a time, and determines the grammar of statements using a _leftmost derivation_ [(LL(1) Parsing)](https://en.wikipedia.org/wiki/LL_parser). 

## Implementation: 
The Tomat0 Compiler implements this with a [Top Down Recursive Descent](https://en.wikipedia.org/wiki/Recursive_descent_parser) method.

### File References: 

- [ast_node.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/ast_node.h) / [ast_node.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/ast_node.c)

- [parser.h](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/include/parser.h) / [parser.c](https://github.com/christiantomato/Tomat0-Compiler/blob/main/src/parser.c)

### 1. Parser Parse





# ARM Code Generation