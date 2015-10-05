program : statements | EOF

statements : simple_statement | block_statement

simple_statement : statement | EOL

block_statement :

statement :  '' | subject verb objects | verb objects

objects: object | object COMMA object


