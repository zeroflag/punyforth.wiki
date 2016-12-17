# Forth is running on my power outlet

<img src="https://cdn.itead.cc/media/catalog/product/cache/1/thumbnail/160x160/9df78eab33525d08d6e5fb8d27136e95/s/m/smart_socket_eu_version_06.jpg" align="left">

The [Sonoff "smart socket"](https://www.itead.cc/smart-socket-eu.html
) is a commercial product that uses an esp8266 chip internally. This happens to be the same chip on which [Punyforth](https://github.com/zeroflag/punyforth) is able to run. The product is advertised as a WiFi capable smart socket that can be controlled by smartphones. I haven't tried the original firmware but I suspect it uses a remote server like most other IoT devices. I don't like this concept at all. 

We're going to replace the factory software in this tutorial with a Forth REPL

## Flashing Punyforth

[Others](http://tech.scargill.net/wifi-smart-socket/) have already covered how to flash the esp8266 in the sonoff socket. Basically you have to solder a 4 pin header onto the board, connect an FTDI cabel (RX to TX and TX to RX) and use the standard esptool.py to flash a firmware.

<img src="http://tech.scargill.net/wp-content/uploads/2016/07/pins.jpg" width="200" height="174" align="right">


Let's choose the modules to install then flash Punyforth to the sonoff device.

```
modules.py --app init.forth core gpio tcp-repl
flash com3
```

We're adding the following wifi settings because this is the first time we're using the device. Also we're starting the tcp-repl in the init.forth.

```forth
str: 'password' str: 'ssid' wifi-connect
repl-start
```

## Controlling the socket


The sonoff socket has a relay that can be controlled by gpio pin 12. 

```forth
12 constant: RELAY 
RELAY GPIO_OUT gpio-mode

: on  ( -- ) RELAY GPIO_HIGH gpio-write ; 
: off ( -- ) RELAY GPIO_LOW gpio-write ; 
```

Turning on and off the power is extremely simple. Just write GPIO_HIGH or GPIO_LOW the 12th pin. 

The socket also has a bright green led light that can be used for general purpose notifications.

```forth
13 constant: LED 
LED GPIO_OUT gpio-mode 

: led-on  ( -- ) LED GPIO_LOW  gpio-write ; 
: led-off ( -- ) LED GPIO_HIGH gpio-write ;

: flash ( n -- ) LED swap times-blink led-off ;

: alert ( -- ) 10 flash ; 
```

I plugged in an ultrasonic humidifier into the sonoff socket. Here is how can I controll it using the tcp REPL from a tablet computer.youtubeThe next step will be to integrate it to my [DHT22 based humidity]() and temperature data logger to to ensure a consistent air humidity level.


[![Humidifier](https://img.youtube.com/vi/LMMCP5c1umE/0.jpg)](https://www.youtube.com/watch?v=LMMCP5c1umE)
