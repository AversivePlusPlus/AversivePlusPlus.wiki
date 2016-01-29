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

##The example code

```c++
#include <hal/uart.hpp>

using namespace HAL;

#define MSG "Hello\n"

auto& MY_UART = SERIAL_USART1; // Choose the UART
auto& TX = A1;                 // Choose the TX pin
auto& RX = A2;                 // Choose the RX pin

int main(int, char**) {
  UART::Settings settings;
  settings.baudrate = 9600;
  settings.parity = UART::Parity::NONE;
  settings.stop_bit = UART::StopBit::ONE_BIT;
  settings.word_size = 8;

  UART::init(MY_UART, TX, RX, settings);

  while(1) {
      UART::write(MY_UART, (u8*)MSG, sizeof(MSG));
    }

  return 0;
}

```

This program is supposed to send "Hello" continuously to the UART interface.
Of course, you need to know the hardware you are compiling for.
Check in the microcontoller's datasheet to see which pin can be used with which UART.