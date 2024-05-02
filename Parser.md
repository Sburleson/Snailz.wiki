
    <h1>Parser Documentation</h1>
    <h2>Overview</h2>
    <p>The parser provided is part of a language processor designed to interpret a custom language, which appears to be a mixture of Python-like syntax with additional constructs such as 'SNAIL', 'IF', 'ELSE', 'WHILE', and 'FOR'. The parser employs the PLY (Python Lex-Yacc) library for lexical analysis and parsing.</p>

    <h2>Parser</h2>
    <p>The parser analyzes the structure of the input text based on the sequence of tokens produced by the lexer. It constructs a hierarchical representation of the input, called an Abstract Syntax Tree (AST). The AST captures the syntactic structure of the program.</p>

    <h1>Grammar Rules for Statements</h1>
    <h2>Assignment Statement</h2>
    <p><strong>Syntax:</strong> NAME = expression</p>
    <p><strong>Functionality:</strong> Assigns the value of an expression to a variable.</p>

    <h2>String Assignment</h2>
    <p><strong>Syntax:</strong> NAME = STRING</p>
    <p><strong>Functionality:</strong> Assigns a string value directly to a variable.</p>

    <h2>Expression Statement</h2>
    <p><strong>Syntax:</strong> expression</p>
    <p><strong>Functionality:</strong> Evaluates an expression and returns its result.</p>

    <h2>If Statement</h2>
    <p><strong>Syntax:</strong> IF expression statement [ELSE statement]</p>
    <p><strong>Functionality:</strong> Executes a statement based on the result of an expression, optionally followed by an else branch.</p>

    <h2>While Loop</h2>
    <p><strong>Syntax:</strong> WHILE (expression) statement</p>
    <p><strong>Functionality:</strong> Repeatedly executes a statement as long as the expression evaluates to true.</p>

    <h2>For Loop</h2>
    <p><strong>Syntax:</strong> FOR (expression statement) statement</p>
    <p><strong>Functionality:</strong> Initializes and checks a condition at the beginning of each loop iteration, executing a statement if the condition is true.</p>

    <h2>Print Statement</h2>
    <p><strong>Syntax:</strong> PRINT(expression)</p>
    <p><strong>Functionality:</strong> Outputs the result of an expression.</p>

    <h2>Specialized Statement (Snail)</h2>
    <p><strong>Syntax:</strong> SNAIL</p>
    <p><strong>Functionality:</strong> Represents a unique action or operation (context-specific).</p>

    <h1>Grammar Rules for Expressions</h1>
    <h2>Binary Operations</h2>
    <p><strong>Operators:</strong> +, -, *, /</p>
    <p><strong>Functionality:</strong> Performs arithmetic operations between two expressions.</p>

    <h2>Unary Minus</h2>
    <p><strong>Syntax:</strong> -expression</p>
    <p><strong>Functionality:</strong> Negates the value of an expression.</p>

    <h2>Grouped Expression</h2>
    <p><strong>Syntax:</strong> (expression)</p>
    <p><strong>Functionality:</strong> Evaluates the expression within parentheses.</p>

    <h2>Comparison and Logical Operators</h2>
    <p><strong>Operators:</strong> >, <, ==, AND, OR</p>
    <p><strong>Functionality:</strong> Performs comparison or logical operations between expressions.</p>

    <h2>List Operations</h2>
    <p><strong>Syntax:</strong> [list_elements]</p>
    <p><strong>Functionality:</strong> Defines a list of elements.</p>

    <h2>List Elements</h2>
    <p><strong>Syntax:</strong> expression [, expression...]</p>
    <p><strong>Functionality:</strong> Defines individual or multiple list elements separated by commas.</p>

    <h2>Sort Function</h2>
    <p><strong>Syntax:</strong> SORT(expression)</p>
    <p><strong>Functionality:</strong> Sorts the elements of a list expression.</p>

    <h2>Boolean Expressions</h2