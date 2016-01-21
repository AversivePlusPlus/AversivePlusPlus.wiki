# The Stream interface

The Stream interface is used to communicate with external systems. It can be used to communicate with personal computer for remote control, with sensors that use advanced protocols, or with others microcontrollers.

This interface is near from C/C++ standards streams interface. Indeed, streams that are not decorated to be formatted can be used similarly as the POSIX standards `read` and `write` functions. Streams that are decorated (understands as in the design pattern Decorator) can be used similarly as standards `std::stream` (with `<<` or `>>` decorators).

## Example : not formatted

```c++
MyUARTStream uart;

uart.write("hello", 6);

char buffer[10];
uart.read(buffer, 10);
```

## Example : formatted
```c++
MyFormattedUARTStream uart;

uart << 42 << "\n";

int answer;
uart >> answer;
```

