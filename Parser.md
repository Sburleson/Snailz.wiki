<h1>Parser Documentation<h1>
<h2>Overview</h2>
The parser provided is part of a language processor designed to interpret a custom language, which appears to be a mixture of Python-like syntax with additional constructs such as 'SNAIL', 'IF', 'ELSE', 'WHILE', and 'FOR'. The parser employs the PLY (Python Lex-Yacc) library for lexical analysis and parsing.

<h2>Lexer</h2>
The lexer is responsible for breaking input text into tokens. Tokens are the smallest units of language syntax. The lexer defines various regular expressions to match tokens like operators, identifiers, and literals. Each token is associated with a type (e.g., NAME, NUMBER, IF, WHILE) and possibly a value.

<h2>Tokens</h2>
<h3>The lexer recognizes the following tokens:</h3>
Arithmetic operators: PLUS, MINUS, TIMES, DIVIDE
Parentheses: LPAREN, RPAREN
Logical operators: AND, OR, NOT
Comparison operators: GR8R, LES, COMPEQU
Assignment and separation symbols: EQUALS, COM
Modulus and exponentiation operators: MOD, EXP
Control flow keywords: IF, WHILE, FOR, ELSE, SNAIL
List manipulation operator: SORT
Identifiers: NAME
Numeric literals: NUMBER
Lexical Analysis: The lexer uses regular expressions to match tokens in the input text. If a token is recognized, it is passed to the parser for further processing.

<h2>Parser</h2>
The parser analyzes the structure of the input text based on the sequence of tokens produced by the lexer. It constructs a hierarchical representation of the input, called an Abstract Syntax Tree (AST). The AST captures the syntactic structure of the program.

<h2>Grammar Rules</h2> 
The parser defines grammar rules using a combination of context-free grammar and Python functions. Each rule specifies how to recognize a specific language construct and how to represent it in the AST.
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