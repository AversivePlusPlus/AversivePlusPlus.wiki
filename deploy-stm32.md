# Presentation


# stlink

## Linux

### Download

You can download the stlink from [this github repository](https://github.com/texane/stlink).

Just type this commande in a shell : 
```bash
git clone https://github.com/texane/stlink.git --depth 1
```

### Compile

The compile sequence is quite standard.
You will need `autotools, libusb-1.0 and pkg-config`installed.

```bash
./autogen.sh
./configure
make
```

### Install

```bash
sudo make install
```

The binaries `st-info, st-utils, st-flash` should have been installed in the directory `/usr/local/bin`

### Use

To flash a binary to a stm32 board (for example, a STM32F4-Discovery)

```bash
st-flash --reset write $<your_binary.bin> 0x08000000
```