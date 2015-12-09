```
program : statements | EOF

statements : simple_statement | block_statement

simple_statement : EOL  | statement EOL

block_statement : INC_INDENT | simple_statement* | DEC_INDENT

statement :  expression : LPAREN expression RPAREN

expression : subject verb | subject verb objects | verb | verb objects

objects: object | object COMMA object

subject : noun | statement

object : noun | statement

noun : integer | float | string | identifier

verb : symbol | identifier

integer : numeral+

numeral : [0-9]

float : integer PERIOD integer

string : DQUOTE ^DQUOTE* DQUOTE

alphabetic : [A-Za-z]

identifier: alphabetic alphanumeric*

alphanumeric : alphabetic | numeral

symbol:  times, slash, plus, minus, assign, equal, neq, lss, leq, gtr, geq,  endsym, comma, varsym, plusassign,minusassign,timesassign,slashassign, exponent,notsym, type, retsym, bitwisexor,compare
```
