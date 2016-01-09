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

## Make

This command will make the library for each supported microcontroller.

```bash
make
```

A build directory should have been created.

## Install

```bash
cd build && make install
```