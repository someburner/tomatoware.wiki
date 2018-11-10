# Overview

Tomatoware's native development environment simplifies compiling binaries for arm & mipsel routers. It accomplishes this by sacrificing **speed** (PC Cross-Compilationn) for **sheer simplicity** (Router Native Compilation). 

This article describes a hybrid-solution to get the benefits of both **speed** and **_moderate_ simplicity**.

## Native Compilation

### Pros
Running `./configure --prefix=/mmc` on the router is a lot easier than cross-compiling, especially when the application you want to compile has other dependencies.  Additionally, many application may requires patches or tricks to be cross-compiled, or may not support being cross-compiled at all. Native compilation removes **many** obstacles when compared to cross-compilation. Overall the process itself is less stressful and much easier to accomplish when it can be done in a native environment.

### Cons
The biggest drawback of native compilation however, is that you are limited to the speed of the router's cpu.  ARM routers have made this process much more bearable since they are **so** much faster.  Most ARM routers are dual-core, so you can _almost_ double the compilation speed running `make -j2`. It's conceivable future routers will even have more cores. However, there is still no comparing an ARM cpu to a workstation x86/x86_64 cpu.

### Solution: A Hybrid Approach
Using an application called `distcc` it is possible to offload the actual compilation over a network connection to a more powerful desktop CPU. There is a little setup involved, so this trades some of tomatoware's simplicity to take advantage of using a faster processor for compilation.


# Setup

### PC
You will need Tomatoware's cross-compilation toolchain on your desktop machine.
```
git clone https://github.com/lancethepants/tomatoware.git
cd tomatoware
make toolchain
```
Adjust `config.mk` if you want mipsel. `make toolchain` will build just the toolchain instead of building all of tomatoware.


You will also need to install distcc from your distribution, or compile it yourself.
Once you have it installed, start the distccd daemon while passing it the PATH of the tomatoware cross-toolchains.

```
PATH=/opt/tomatoware/arm-soft-mmc/usr/bin/:/opt/tomatoware/mipsel-soft-mmc/usr/bin/:$PATH \
distccd \
--allow 192.168.1.0/24
```
You may need to give the full path to `distccd` if it's not in your PATH, and adjust `--allow` for your local network.

### Router
On the router, edit `/mmc/etc/distcc/hosts`, replacing `127.0.0.1` with the IP address of your PC.


Now you're set.

On the router configure the sources as you usually would.
```
./configure --prefix=/mmc
```



Then compile.

**ARM:**
```
make \
-j4 \
CC="distcc arm-linux-gcc" \
CXX="distcc arm-linux-g++"
```

**Mipsel:**
```
make \
-j4 \
CC="distcc mipsel-linux-gcc" \
CXX="distcc mipsel-linux-g++"
```

Adjust the `-j` option with the number for cores/threads your PC has.