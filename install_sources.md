# Install Aversive++ from sources

## Clone

First, you may clone the repository, but since the project uses submodules, it is better to use some extra options : 

```bash
git clone --recursive https://github.com/AversivePlusPlus/AversivePlusPlus.git
```

If you cloned the repository without this option, and you don't want to clone the repository again, you can do this : 

```bash
git submodule update --init -r
```

## Prerequisites

The library needs some software installed to be compiled.
Here are distribution-specific scripts for installing prerequisites packages : 

 - [ubuntu](https://github.com/AversivePlusPlus/ci/blob/master/ubuntu/install.sh)
 - [debian](https://github.com/AversivePlusPlus/ci/blob/master/debian/install.sh)

## Make

This command will make the library for each supported microcontroller.

WARNING : building the library for all support microcontroller can be long.
If you only want to use it on a few targets, you may follow the section "Install only some packages" below.

```bash
make
```

A build directory should have been created.

## Install

```bash
sudo make install
```

# Install only some packages

You can install or compile each part of Aversive++ separately.

The part you will need to install is : 
 - interface

Then, you can choose the targets you want to install by specifying the microcontoller's name (lowercase)

```bash
make interface
make $MCU
```

Then, to install all compiled packages : 
```bash
sudo make install
```