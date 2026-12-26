# Build

Run following command to get the source code:

`git clone https://github.com/sPyOpenSource/jcore.git --recursive`

Run following command to compile requires [clang](https://clang.llvm.org):

`make`

It produce a kernel: jxcore.
Run following command to clean the old build:

`make clean`

You are required to have compile [Java bytecode](https://en.wikipedia.org/wiki/Java_bytecode) to machine code. The AOT [compiler](https://github.com/sPyOpenSource/compiler) will produce a module called code.zip. You have to put both file on the root of your booting media. The kernel is using [multiboot](https://wiki.osdev.org/Multiboot) version 2. Choose any boot loader you like which support multiboot version 2. You also need a minimal [JDK](https://github.com/sPyOpenSource/os). The demo application is [here](https://github.com/sPyOpenSource/applications).

Test in [qemu](https://www.qemu.org/):

`make run`

# Contribute

Join us on: [Discord](https://discord.gg/jeBfSkqKN9) or [Git Server](http://s55969da3.adsl.online.nl/git/index.html#item/40)