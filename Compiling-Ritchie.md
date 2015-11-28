# Compiling The Compiler
To compile the compiler you will need:
* Linux
* Flex
* Bison
* GCC

From there you can either run the make.sh using the
`./make.sh` command or run all the parts individually.
* `bison -d ritchie.y`
* `flex ritchie.l`
* `gcc preproc.c ObjectTree.c ritchie.tab.c lex.yy.c ritc.c errors.c -lfl -o ritc`
* `./ritc -t <your_file.rit>`

And then of course execute your program using `./a.out` including the `-t` flag when you want the object tree printed out.