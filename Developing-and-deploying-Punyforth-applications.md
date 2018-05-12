## A simple blinker application

In this tutorial we're going to develop a simple Punyforth appication that will blink a led.

Open a text editor and enter the following program.

```forth
( This is a simple Punyforth application that blinks a LED )
GPIO load \ load GPIO module first otherwise we won't be able to use GPIO related words

\ This constant defines the GPIO pin that is attached to a LED
13 constant: LED \ D7 leg on a nodemcu devboard

\ Let's define a new word that will blink the LED 10 times
: start-blinking ( -- )
    println: 'Starting blinking LED'
    LED 10 times-blink
    println: 'Stopped blinking LED' ;

\ execute the previously defined word
start-blinking
```

Save the file as blinker.forth.

## Flashing

```bash
$ cd arch/esp8266/bin
$ python flash.py /dev/ttyUSB4 --main blinker.forth
```

This command will flash the binaries and the source code of Punyforth modules. 

After you reset the esp, you should see the led blinking 10 times. If you attach a serial terminal to the esp, you'll be able to invoke the start-blinking again, and see the printouts.

## Loading modules

If you run the following command you'll see the available modules. In the blink example we've already used one of them (GPIO).

``bash
$ python flash.py --help
```

Modules can be loaded with the _load_ word.

For example:

```forth
(stack) DECOMP load
...
(stack) decompile: abs
16r3FFE8D00:  <entercol>
16r3FFE8D04:  compile-time                                                
16r3FFE8D08:  [']                                                         
16r3FFE8D0C:  branch0                                                     
16r3FFE8D10:  ,                                                           
16r3FFE8D14:  prepare-forward-ref                                         
16r3FFE8D18:  <exit>  
```

This will load the decompiler. You can execute this interactively in the REPL or put it somewhere inside your program (typically at the beginning of the file). It will load the source code of the module from the flash and compile it into the memory of the esp. Due to the limited amount of available memory, it is advised to check how much free space is left after loading a module.

You can do this by using the _freemem ( -- n )_ word. This gives back the available Forth dictionary space (or heap memory) in bytes.


```forth
(stack) freemem
(stack 13088) 
```


## Terminal settings

Use these settings for [CoolTerm](http://freeware.the-meiers.org) (Cross-platform with GUI) or [Termite](https://www.compuphase.com/software_termite.htm) (Windows with GUI):
```
Baud rate: 115200 bps. 
Local echo: on
Line mode: enabled
```

Picocom (command line terminal) should work too with these settings:

```bash
picocom /dev/ttyUSB4 -b 115200 --omap crlf --echo --imap delbs
```

Although I recommend using either Termite or CoolTerm because picocom sends characters over as you type them in so you cannot use backspace to correct typos.

## Sending files without persistently storing in flash

If you just want to send some code without storing it in the flash memory of the esp, you can use the following command (or you can use your favorite serial terminal application with file upload support).

```bash
cat file.forth > /dev/ttyUSB4
```

This will send the content of file.forth to the given serial port. But first run the above picocom command to have the port configured in the appropriate way.

### For example

Open picocom in a terminal window.

```bash
picocom /dev/ttyUSB4 -b 115200 --omap crlf --echo --imap delbs
```

Execute the following in a different terminal window.

```bash
echo ": hello ( -- ) println: 'Hello World' ;" > hello.forth
cat hello.forth > /dev/ttyUSB4
```

Now if you type hello in picocom, you should see the 'Hello World' message.

If you restart or crash the esp and try to call the hello world again, you'll get an undefined word error.

### Using markers to forget words

Because of the Forth [Hyper Static Global Environment](http://wiki.c2.com/?HyperStaticGlobalEnvironment) a redefinition of a word won't remove the pervious version of the word.

```forth
: myword println: 'ver1' ;
freemem . cr \ prints out the available dictionary space

: myword println: 'ver2' ;
freemem . cr \ the available dictionary space is smaller than before

: myword println: 'ver3' ;
freemem . cr \ the available dictionary space is smaller than before
```
If you don't want to run out of memory during development, you'll need to learn about the _marker:_ word. This word creates a restorable checkpoint.

To be more precise, the _marker:_ word creates a new word whose execution semantics are to remove itself and everything defined after it.

```forth
\ print out available dictionary space
freemem . cr

\ create a marker whose name is -checkpoint
marker: -checkpoint

\ this definition will consume some of the dictionary space
: hello println: 'hello world' ; 
hello
freemem . cr \ dictionary space is less than before

\ Forget every definitions that were made after the marker (including the marker)
-checkpoint  

hello \ hello is no longer defined
freemem . cr \ available dictionary space is same as before
```

If you keep sending code during development put this 2 lines in the beginning of the file to avoid running out of memory.

```forth
-checkpoint
marker: -checkpoint
```