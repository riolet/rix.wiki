# Compiling The Compiler
To compile the compiler you will need:
* Linux
* Flex
* Bison
* GCC

From there you can either run the make.sh using the
`./make.sh` command or run all the parts individually.
1. 1. bison -d ritchie.y
1. 2. flex ritchie.l
1. 3. gcc preproc.c ObjectTree.c ritchie.tab.c lex.yy.c ritc.c errors.c -lfl -o ritc
1. 4. ./ritc -t <your_file.rit>