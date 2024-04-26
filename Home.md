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
