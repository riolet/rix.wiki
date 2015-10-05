program : statements | EOF

statements : simple_statement | block_statement

simple_statement : statement | EOL

block_statement : INC_INDENT | simple_statement * | DEC_INDENT

statement :  EMPTY_LINE | subject verb | subject verb objects | verb | verb objects

objects: object | object COMMA object

subject : noun | statement

object : noun | statement

noun : integer | float | string | identifier



 

