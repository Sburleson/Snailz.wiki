Welcome to the Snailz wiki!

<html>
<body>
Module Documentation:

    This module provides a base class for creating lexer/parser using PLY (Python Lex-Yacc). It also includes a subclass called Snailz, which implements a simple programming language with basic functionalities.

Classes:

    1. ASTNode:
        - Represents a node in the Abstract Syntax Tree (AST).
        - Attributes:
            - type: Type of the node.
            - children: List of child nodes.
            - value: Value associated with the node.

    2. Parser:
        - Base class for a lexer/parser that defines rules as methods.
        - Attributes:
            - tokens: Set of token names recognized by the lexer.
            - precedence: Operator precedence rules.
            - symbol_table: Dictionary to store variable values.
        - Methods:
            - __init__(self, **kw): Initializes the parser and builds lexer/parser.
            - run(self): Starts the interactive shell for the parser.

    3. Snailz (inherits from Parser):
        - Subclass of Parser implementing a simple programming language.
        - Tokens defined: PLUS, MINUS, TIMES, DIVIDE, LPAREN, RPAREN, NAME, NUMBER, AND, OR, GR8R, LBRA, RBRA, COM, COMPEQU, EQUALS, LES, MOD, SORT, NOT, EXP, IF, WHILE, FOR, ELSE.
        - Custom Tokens Added: IF, WHILE, FOR, ELSE.
        - Operator Precedence Customized.
        - Methods:
            - bogo_sort(self, lst): Performs Bogo sort on a list.
            - is_sorted(self, lst): Checks if a list is sorted.
            - eval(self, node): Evaluates an AST node.
            - print_ast(self, node, indent=0): Prints the AST with proper indentation.
            - Grammar rules for expressions and statements.

        Grammar Rules:
            - statement_assign: Assigns a value to a variable.
            - statement_expr: Evaluates an expression.
            - expression_binop: Binary operations (+, -, *, /).
            - expression_uminus: Unary minus operation.
            - expression_group: Grouped expression.
            - expression_number: Numeric literal.
            - expression_name: Variable name.
            - expression_exp: Exponentiation operation.
            - expression_mod: Modulus operation.
            - expression_gr8r: Greater than comparison.
            - expression_les: Less than comparison.
            - expression_compequ: Equality comparison.
            - expression_lbra: Left bracket.
            - expression_rbra: Right bracket.
            - expression_list: List literal.
            - list_elements: Elements of a list.
            - expression_bogo_sort: Bogo sort operation.
            - expression_and: Logical AND operation.
            - expression_or: Logical OR operation.
            - expression_not: Logical NOT operation.
            - statement_if: Conditional statement (IF).
            - statement_while: While loop statement.
            - statement_for: For loop statement.
            - error: Error handling for syntax errors.

Example Usage:
    # Create an instance of the Snailz parser
    snailz = Snailz()
    
    # Run the parser
    snailz.run()

    # After parsing, print the Abstract Syntax Tree (AST)
    ast_root = snailz.parse_result
    snailz.print_ast(ast_root)

</b><!--EndFragment-->
</body>
</html>

</b><!--EndFragment-->
</body>
</html>

<body>

<h1>Snailz Language Syntax</h1>

<h2>Data Types</h2>
<p>Snailz language supports the following data types:</p>
<ul>
  <li><strong>Integer</strong>: Numeric values without decimal points.</li>
  <li><strong>String</strong>: Sequence of characters enclosed in single or double quotes.</li>
  <li><strong>List</strong>: Ordered collection of elements enclosed in square brackets.</li>
  <li><strong>Boolean</strong>: True or False.</li>
</ul>

<h2>Expressions</h2>
<p>Expressions in Snailz language can include:</p>
<ul>
  <li><strong>Arithmetic Operations</strong>: Addition (+), Subtraction (-), Multiplication (*), Division (/), Modulo (%).</li>
  <li><strong>Comparison Operations</strong>: Greater Than (>), Less Than (<), Equal To (==), Not Equal To (!=).</li>
  <li><strong>Logical Operations</strong>: AND (&), OR (|), NOT (!).</li>
  <li><strong>Function Calls</strong>: Invoking predefined or user-defined functions.</li>
</ul>

<h2>Statements</h2>
<p>Snailz language supports various types of statements:</p>
<ul>
  <li><strong>Variable Assignment</strong>: Assigning a value to a variable using the equals sign (=).</li>
  <li><strong>Conditional Statements</strong>: IF, ELSE, ELSE IF (supported in the form of IF-ELSE statements).</li>
  <li><strong>Looping Statements</strong>: WHILE, FOR (iteration over a sequence).</li>
  <li><strong>Control Flow Statements</strong>: BREAK, CONTINUE (used within loops).</li>
</ul>

<h2>Functions</h2>
<p>Functions in Snailz language are defined using the following syntax:</p>
<pre>
<code>
def function_name(parameter1, parameter2, ...):
    # Function body
    # Indentation is crucial in Snailz language
    statement1
    statement2
    ...
</code>
</pre>
<p>Functions can return values using the <code>return</code> statement.</p>

<h2>Example Snippets</h2>
<p>Here are some example snippets demonstrating the syntax:</p>
<pre>
<code>
# Variable assignment
x = 10
name = "Snailz"

# Conditional statement
if x > 5:
    print("x is greater than 5")
else:
    print("x is not greater than 5")

# Looping statement
while x > 0:
    print(x)
    x = x - 1

# Printing
var = 7
ThereneverisaslowerpaceThansnailscompetinginarace(var)

</code>
</pre>

</body>