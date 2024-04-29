<title>Lexer Generator Usage and Token Types</title>
</head>
<body>

<h2>Lexer Generator Usage and Token Types</h2>

<p>A lexer generator is a tool used to generate lexical analyzers (lexers) based on specified token definitions. It helps in breaking down input strings into tokens, which are the smallest units of meaning in a programming language. One popular lexer generator is PLY (Python Lex-Yacc).</p>

<h3>Usage of Lexer Generator:</h3>

<ol>
  <li><strong>Token Definition</strong>: Define token types using regular expressions in the lexer class.</li>
  <li><strong>Tokenization</strong>: The lexer scans the input string and matches the tokens based on the defined regular expressions.</li>
  <li><strong>Tokenization Errors</strong>: Handle errors for unrecognized characters.</li>
  <li><strong>Token Output</strong>: Tokens are produced as output for further processing by the parser.</li>
</ol>

<h3>Token Types Designed:</h3>

<ul>
  <li><strong>Arithmetic Operators</strong>: PLUS, MINUS, TIMES, DIVIDE</li>
  <li><strong>Parentheses</strong>: LPAREN, RPAREN</li>
  <li><strong>Logical Operators</strong>: AND, OR</li>
  <li><strong>Comparison Operators</strong>: GR8R (Greater Than), LES (Less Than), COMPEQU (Equal To)</li>
  <li><strong>Miscellaneous</strong>: LBRA (Left Square Bracket), RBRA (Right Square Bracket), COM (Comma), EQUALS (Assignment), MOD (Modulo), SORT</li>
  <li><strong>Control Flow Keywords</strong>: IF, WHILE, FOR, ELSE</li>
  <li><strong>Custom Token</strong>: SNAIL</li>
</ul>

<p>These token types help in parsing and understanding the structure of the input code.</p>

</body>