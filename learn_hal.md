# The HAL interface

The Hardware Abstraction Layer is the interface that enables you to control any microcontroller.
It's aim is to provide the same interface for any hardware used. It is available for the advanced users who wants to do their own devices. If you just want to create an application that can be executed on Simulator as well as microcontrollers, consider using the Device interface.

## Interfaces

The HAL interface is separated into several interfaces that are related to a specific hardware you can find in a microcontroller.

### GPIO

General Purpose Input/Output is the hardware that manages a microcontroller's pins.
Generally, pins are grouped into ports. So that, a pin's identifier is the "port's number" and the "offset" in the port. (Be careful, the "offset" is widely called "pin" in datasheets ! To avoid confusion, we chose to call a "pin" the union of the "port's number" and the "offset", which designate a real piece of metal that goes out of the microcontoller's case ;) )

For example, let's take the third pin of the second port.
Since the ports are generally named with letters, the second port is B.
And offsets are generally numbered from 0, so that the offset will be 2.
As a result, the pin name is "B2".

The HAL GPIO interface enable you to use pins or entire ports.

In the pin's case, you have to initialize it with the `init` function (as Input or Output), and use it with `getValue` or `setValue`.

## TIMER

## UART

## PWM

Here is an example code to set a PWM : 

```c++
#include <hal/pwm.hpp>

// First, the timer must be initialized
TIMER::Settings settings;
settings.period = 1000000; // 1 second
TIMER::init(TIMER1, settings);

// Then you can initialize any pwm channel of the timer
PWM::Settings pwm_settings;
pwm_settings.polarity = PWM::Polarity::HIGH;
PWM::init(TIMER1_CH1, A1, pwm_settings);

TIMER::start(); // Always start the timer ;)

PWM::setPulseWidth(TIMER1_CH1, 10); // Do what you want !
```

## ENCODER