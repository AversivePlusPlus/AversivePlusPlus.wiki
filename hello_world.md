# Hello World

##Download the template project

The template project is a minimal project that can compile on any supported architecture, if specified.
You can download it from github : 

```
git clone https://github.com/AversivePlusPlus/template-project.git
```

##Presentation of the directory tree

```
+-- template-project
|   +-- src
|   |   +-- main.cpp
|   +-- Makefile
|   +-- CMakeLists.txt
```

#### `src`

The source directory. You can add any file with the following extensions : 
```
c, h, cpp, hpp, s
```
And the file will be automatically added to the project.

#### `src/main.cpp`

The default source file.
It contains the minimal code to be compiled.

#### `CMakeLists.txt`

Aversive++ uses CMake to be compiled.
The library provides the CMake toolchain configuration to compile on any supported target.

#### `Makefile`

Even if the project uses CMake, the templates provides a Makefile, to ease the configuration of the toolchain (mainly).

##Configure the Makefile

The Makefile can be currently configured with 3 variables : 

```Makefile
AVERSIVE_ROOT=/usr/local/AversivePlusPlus   # The directory containing the Aversive++ library
MCU=stm32f407vg                             # The target microcontroller

NAME=example                                # The project name
```

##Compile

You just need to execute this command in the directory `template-project`

```
make
```

The final binary (in elf format) will be `build/$NAME`.