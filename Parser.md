<h1>Parser Documentation<h1>
<h2>Overview</h2>
The parser provided is part of a language processor designed to interpret a custom language, which appears to be a mixture of Python-like syntax with additional constructs such as 'SNAIL', 'IF', 'ELSE', 'WHILE', and 'FOR'. The parser employs the PLY (Python Lex-Yacc) library for lexical analysis and parsing. 


<h2>Parser</h2>
The parser analyzes the structure of the input text based on the sequence of tokens produced by the lexer. It constructs a hierarchical representation of the input, called an Abstract Syntax Tree (AST). The AST captures the syntactic structure of the program.

Grammar Rules for Statements
Assignment Statement:
Syntax: NAME = expression
Functionality: Assigns the value of an expression to a variable.
String Assignment:
Syntax: NAME = STRING
Functionality: Assigns a string value directly to a variable.
Expression Statement:
Syntax: expression
Functionality: Evaluates an expression and returns its result.
If Statement:
Syntax: IF expression statement [ELSE statement]
Functionality: Executes a statement based on the result of an expression, optionally followed by an else branch.
While Loop:
Syntax: WHILE (expression) statement
Functionality: Repeatedly executes a statement as long as the expression evaluates to true.
For Loop:
Syntax: FOR (expression statement) statement
Functionality: Initializes and checks a condition at the beginning of each loop iteration, executing a statement if the condition is true.
Print Statement:
Syntax: PRINT(expression)
Functionality: Outputs the result of an expression.
Specialized Statement (Snail):
Syntax: SNAIL
Functionality: Represents a unique action or operation (context-specific).
Grammar Rules for Expressions
Binary Operations:
Operators: +, -, *, /
Functionality: Performs arithmetic operations between two expressions.
Unary Minus:
Syntax: -expression
Functionality: Negates the value of an expression.
Grouped Expression:
Syntax: (expression)
Functionality: Evaluates the expression within parentheses.
Comparison and Logical Operators:
Operators: >, <, ==, AND, OR
Functionality: Performs comparison or logical operations between expressions.
List Operations:
Syntax: [list_elements]
Functionality: Defines a list of elements.
List Elements:
Syntax: expression [, expression...]
Functionality: Defines individual or multiple list elements separated by commas.
Sort Function:
Syntax: SORT(expression)
Functionality: Sorts the elements of a list expression.
Boolean Expressions:
Values: TRUE, FALSE
Functionality: Represents boolean constants.
Error Handling
Error Function:
Functionality: Prints an error message if there's a syntax error in the parsed data.

<h2>Grammar Rules</h2> 
The parser defines grammar rules using a combination of context-free grammar (CFG) and Python functions. Each rule specifies how to recognize a specific language construct and how to represent it in the AST.
Abstract Syntax Tree (AST): The AST consists of nodes representing different language constructs. Each node has a type corresponding to the construct it represents and may have children nodes and a value.

<h2>ASTNode Class</h2>
The ASTNode class represents a node in the Abstract Syntax Tree. It has the following attributes:

type: Represents the type of the construct (e.g., expression, statement, number).
children: Contains a list of child nodes representing sub-constructs.
value: Holds the value associated with the node (e.g., numeric value, variable name).
Parser Class
The Parser class serves as the base class for the lexer/parser and provides common functionality. It initializes the lexer and parser, sets up debugging options, and defines methods for running the parser and printing the AST.

Snailz Class
The Snailz class extends the Parser class and implements the specific grammar rules and evaluation logic for the custom language. It defines tokens, precedence, lexer rules, parser rules, evaluation functions, and error handling.

Evaluation Logic
The parser includes logic for evaluating expressions, executing control flow statements (IF, WHILE, FOR, ELSE, SNAIL), performing assignments, and handling arithmetic and logical operations. Evaluation involves recursively traversing the AST and interpreting each node according to its type.

Usage
To use the parser, create an instance of the Snailz class and call its run() method. This method prompts the user to input text representing the program code. The parser then processes the input, builds the AST, and prints it. After parsing, the AST can be accessed for further analysis or interpretation.