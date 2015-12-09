# Compiling The Compiler
To compile the compiler you will need:
* Linux
* Flex  (version 2.5.35 used for development)
* Bison (version 3.0.2 used for development)
* GCC   (version 4.8.4 used for development)

You can build the ritchie compiler `ritc` with the following commands:
`make clean; make`

You can quickly run a ritchie program with `ritchie.sh`. For example, to run program.rit, you'd issue the command:
`./ritchie.sh program.rit`

If you want to just build the program, you would call `ritc`:
`./ritc program.rit`

This will produce `out.c` and `out.h`. You can use gcc to build `out.c`. Make sure to include `libm` with `-lm`.

There's also the option to use our friend wizard `wizard.sh` to do all of the steps above.