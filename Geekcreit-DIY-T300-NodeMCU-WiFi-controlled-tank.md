# Introduction

This is a tutorial about controlling a esp8266 based caterpillar with a gamepad. The tank has an aluminum alloy chassis, 2 DC motors, L293D motor driver, and a doit NodeMCU development kit. I bought mine at [banggood](http://www.banggood.com/Geekcreit-DIY-T300-NodeMCU-Aluminum-Alloy-Metal-Wall-E-Tank-Track-Caterpillar-Chassis-Smart-Robot-Kit-p-1005731.html)

The built in firmware uses a  to receive UDP commands from a smartphone than translates those messages to GPIO commands. 
I deleted the built-in firmware and installed Punyforth on the devboard.

# Control

After studying the offical [Lua script](https://github.com/SmartArduino/DoitCar/blob/master/sta/DoitCarControlSTA.lua), I managed to recreate the control program in Punyforth.

The robot uses a L293D motor driver that can be

The default pin setup looks as the following:

```forth
5 constant: PIN_SPEED_1 \ D1
4 constant: PIN_SPEED_2 \ D2
0 constant: PIN_MOTOR_1 \ D3
2 constant: PIN_MOTOR_2 \ D4
```

We have 2 pins for controlling the 2 DC motors, and 2 other pins for controlling the speed. For example writing GPIO_HIGH to both of the motor pins makes the tank move forward to a certain speed. The speed can be adjusted by PWM signals sent to the speed controlled pins.

Let's create a Forth word for each of the directions.

```forth
: forward ( -- ) GPIO_LOW  GPIO_LOW  ;
: back    ( -- ) GPIO_HIGH GPIO_HIGH ;
: left    ( -- ) GPIO_LOW  GPIO_HIGH ;
: right   ( -- ) GPIO_HIGH GPIO_LOW  ;
```

As you can see, GPIO_HIGH, GPIO_LOW represents a right turn, because it makes motor1 spin backward and motor2 spin forward.

The word *direction* sets the given direction by writing digital values to the motor pins.

```forth
: direction ( v1 v2 -- )
    PIN_MOTOR_2 swap gpio-write
    PIN_MOTOR_1 swap gpio-write ;
```

