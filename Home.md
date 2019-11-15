Welcome to the jcore wiki!

# Java OS kernel

This is a Java OS [microkernel](https://en.wikipedia.org/wiki/Microkernel) project. It is written in [Assembly](https://en.wikipedia.org/wiki/Assembly_language), [C](https://en.wikipedia.org/wiki/C_(programming_language)) and [Java](https://en.wikipedia.org/wiki/Java_(programming_language)). It is implemented as an extended [Java virtual machine](https://en.wikipedia.org/wiki/Java_virtual_machine), adding support to the Java system for necessary features such as protection domains and hardware access, along with a number of components written in [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) that provide kernel facilities to applications running on the computer. 

## Build

Run following command to get the source code:

`git clone git://s55969da3.adsl.online.nl/jx/jcore.git --recursive`

This is a [NetBeans](https://netbeans.org/) project. It requires [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) [bytecode](https://en.wikipedia.org/wiki/Java_bytecode) [compiler](https://github.com/sPyOpenSource/compiler).