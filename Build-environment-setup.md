https://github.com/SuperHouse/esp-open-rtos
https://github.com/pfalcon/esp-open-sdk/

```bash
$ mkdir ~/esp
$ cd ~/esp
$ git clone https://github.com/pfalcon/esp-open-sdk.git
```

```bash
$ sudo sudo apt-get install make unrar-free autoconf automake libtool gcc g++ gperf \
    flex bison texinfo gawk ncurses-dev libexpat-dev python-dev python python-serial \
    sed git unzip bash help2man wget bzip2
$ sudo apt-get install libtool-bin
$ cd esp-open-sdk
$ make toolchain esptool libhal STANDALONE=n
$ export PATH=$PATH:/esp/esp-open-sdk/xtensa-lx106-elf/bin
```

```bash
$ cd ..
$ git clone --recursive https://github.com/Superhouse/esp-open-rtos.git
$ cd esp-open-rtos/examples
```

```bash
$ git clone https://github.com/zeroflag/punyforth.git
$ cd punyforth/arch/esp8266/rtos/user
$ make
```