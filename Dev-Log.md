Rough bullet points on tasks completed, changes made, and things to do.

## May 1st 2026:

### Completed
- Familiarizing myself with the code base again after a long time away. 
- Created wiki pages to add documentation and logs to help keep future me on track. 
- Set up Doxygen for documentation.
- Changes to array_list.h/array_list.c: 
   - ensured expand_capacity() in array list was private.
   - cleaned free function.
   - commented using Doxygen conventions. 

### TODO
- Continue reading through code in the workflow order (go through lexical analysis, parsing, ...) and comment using Doxygen, 
  to get up to date with the current codebase. 
- After that is done, need to get back to work on code gen and fix some bugs with parsing. 

## May 2nd 2026: 

### Completed
- Went through token.h and did the Doxygen comments. 
- Removed struct tag and left typedef alias for cleanliness, and made Doxygen parsing easier / make more sense. 

### TODO
- Go through token.c and then lexer.h/lexer.c. 

## May 3rd, 2026:

### Completed
- Went through the lexical analysis flow.
- Made functions in lexer.c which should have been private, private. 
- Doxygen comments for lexer.h/lexer.c complete. 
- Created and worked on Compilation Pipeline wiki to outline clear flow.

### TODO
- Go through file_reader.h/file_reader.c (read and do Doxygen). 
- Go through main and follow the next step of flow (syntactic analysis). 

## May 4th, 2026:

### Completed
- Documented file_reader. 
- Reminded myself on the syntactic analysis theory, documented in the Compilation Pipeline wiki.
   - Reviewed LL(1) Parsers and the recursive descent algorithm. 
- Documented ast_node.h and removed unnecessary struct tags for clarity. 
- Documented ast_node.c and discovered conflicts with memory freeing, initiating a reflection on ownership throughout the pipeline: 
   - During parsing, token strings will be duplicated with strdup(), and then the tokens list can be freed along with the parser. 
   - The generated ASTNode root will live through the code gen pass and can then be freed once the assembly is written. 

### TODO
- Rewrite free algorithm for ast_node. 
- Go through parser.h and parser.c and review freeing. 

## May 5th, 2026:

### Completed
- Cleaned parser.h / parser.c
   - Made helper methods private.
   - Doxygen comments for docs.
   - Rework freeing. 
- Ensured correct freeing and ownership through each compilation stage, by modifying free_ast_node and free_parser. 

### TODO
- REWORK.
- I want to introduce proper scope to create stack frames, and use hashing for symbol tables instead of a linear search.
- Will be branching for a while...

## May 6th, 2026:

### Completed
- New branch: scope, where we implement scope correctly instead of just one global scope. Each scope will have its own symbol table, so we are implementing symbols correctly now with a hash table. 
- Finished defining symbols in symbol.h and symbol.c
- Finished the scope.h definition and hash_table.h
- Implemented the hash_table.h with separate chaining and a polynomial hash code for the symbol name as key. 
- Finished implementing the scope.c file. We are now setup to work closely on the parsing phase and do a _single pass semantic analysis_, adding variables to symbol tables as we parse. 

### TODO
- Rework ast_node to include the Symbol data type for members, instead of a char* var name? 
- Conduct a single pass semantic analysis and figure out which data should live through to code gen. 
- Proper code gen coming soon...

## May 7th, 2026:

### Completed
- Added a reference to scope for each ast node. 
- Created a program struct which holds root node and list of scopes, to help with the scope ownership problem and freeing all of them after code gen. 
- Created new branch, semantic-analysis
   - In parser.c, used our knew classes to do semantic checks and add newly declared variables to the scopes symbol table. 
- Currently we have just initialized a global scope. Going to get code gen properly working now before expanding to multiple scopes. 

### TODO
- Code Generation.
   - Figure out if we are going to be using the 64 bit registers vs the lower halfs (what are the pros and cons?), and setting the offsets for each scopes symbol table add.
   - Rework our old code gen so it is cleaner and more modular. 
   - The ARM64 uses a full descending stack, so implement stack frames with that in mind. 

## May 8th, 2026:

### Completed
- Reworked symbol struct to have a union to hold data based on what type of symbol it is (var, func). 
- Added those changes to parsing.
- Reviewed theory on stack frames. 
- Learned ARM64 coding syntax like directives, register widths, important registers like x29 (fp). 
- Thought about the global scope and how the main entry needs to create the very first stack frame.
- created the arm64_generation header file and outlined the public functions to get a sense of flowww.

### TODO
- Take a little break and work on my syntax rules and add some fun key words.
- Thinking about entry point, parsing rules.
- Go over the symbol creation and table adding one more time and make sure it makes sense!!
- Code gen soon.

## May 9th, 2026:

### Completed
- Added all tokens that we will probably ever need, and keywords.
- Decided to give up on float data. 
- Decided to postpone conditionals until after code gen. 

### TODO
- Add the new ASTNodes and figure out how they should be defined. 
- Drive home that ASTNodes should not contain symbol references, purely a syntactic model!!

## May 10th, 2026:

### Completed
- Worked on function declaration node. 

### TODO
- Maybe make a parameter node. 

## May 11th, 2026:

### Completed
- Added all needed ASTNodes.
- Worked through parsing algorithm, adding parsing for functions and instructions like return statements.
- Used scope to enter function scopes and put parameters in the symbol table.
- Set parameter offsets (which are positive, and after FP and LR so +16 bytes).
- Added semantic checks to functions.
   - existence of function that is called.
   - argument type checks. 
   - correct amount of arguments.

### TODO
- Add better parsing error handling. 
- Develop an output of scopes after parsing for debugging. 
- After we can seriously get to code gen!!!

## May 12th, 2026:

### Completed
- Added more graceful parser error handling.
- Implemented output of scopes, and all data seems to be correct to go into arm generation.

### TODO
- Create a context struct to pass into recursive walk.
- Start generating assembly for really small programs with only global scope.
- Add generation for global variables.

## May 13th, 2026:

### Completed
- Created the context struct.
- Created a updated register manager.
- Wrote code gen to setup and collapse a stack frame, loading and storing variables.
- Almost done our initial goal, having trouble with calling arms built in print tho

### TODO
- Fix integer printing
- Continue code gen for other ast_nodes (do binary op next). 

## May 14th, 2026:

### Completed
- Fixed integer printing. 
- Generated assembly for binary and unary operations. 
- Finished compilation pipeline wiki :)
- Worked on README, SYNTAX, and updated old notes on repo. 
- Got shadow banned from github for trying to upload my documentation to github pages!!!!!!!!

### TODO
- Submit ticket to get unbanned 
- Focus hard on string and function assembly generation. 

## May 15th, 2026

### Completed
- Tracking strings and emitting labels in .data for use!

### TODO
- Subroutines.

## May 16th, 2026

### Completed
- Subroutines work kind of.

### TODO
- Fix nested subroutines by spilling parameters to the stack. 

## May 17th, 2026

### Completed
- Implemented parameter spill to stack for nested subroutines.
- Testing lots of programs.

### TODO
- Implement void functions. 

## May 18th, 2026

### Completed
- Implemented single line function calls (as a way of implementing void functions - you still have to specifiy return and return, but can just not be used)
- Did a large program test discovering bugs and fixing as needed. 

### TODO
- Time for conditionals to finish up the language. 

## May 19th, 2026

### Completed
- Added boolean connectives and comparison operators.
- Added if and while ast nodes.
- Added parsing for terminal booleans, if and while, and also added void function support.

### TODO
- Implement our conditional parsing functions
   - static ASTNode* parse_comparison(Parser* parser) 
   - static ASTNode* parse_equality(Parser* parser) 
   - static ASTNode* parse_boolean_term(Parser* parser) 
   - static ASTNode* parse_boolean_expression(Parser* parser)

## May 20th, 2026

### Completed
- Implemented conditional parsing. 
- Generated assembly for all new binary operations and logical negation.
- Generated assembly for if and while loops. 
- Fixed bug fixes with labels and nesting. 

### TODO
- tomato throw.
- test and bug fixes.
- JSON syntax highlighting.

## May 21st, 2026

### Completed
- Implemented tomat0 throw to end runtime. 
- Syntax highlighting.

### TODO
- Documentation on syntax, write examples.
- Publish syntax extension. 

## May 22nd, 2026

### Completed
- Examples and main.tmt program.
- Lots of register allocation bug fixing and backslash escape sequence.

### TODO
- Syntax Documentation

## May 23rd, 2026

### Completed
- Documented Syntax Wiki

### TODO
- Now just wait to get unbanned to publish extension and deploy pages documentation!

## May 28th, 2026

### Completed 
- Finished all wiki docs and pushed final Doxygen

### TODO
- Waiting to be unbanned :]