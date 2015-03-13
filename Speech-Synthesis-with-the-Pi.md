# Description

Have a text-to-speech engine for user interaction at fixed locations / points-of-interest to interact with users.

![](https://raw.githubusercontent.com/wiki/crossbario/crossbarexamples/images/iot_speech_synthesis.jpg)

# Required Hardware

Hardware wise, this should work great on both the Pi 1 and Pi 2. Both have 3.5mm audio output jackets.

1. Pi 1 or Pi 2 with Power Supply
2. Active Speakers with 3.5mm audio cable
3. USB Wifi Stick (when the Pi should hook up to DSL Router over Wifi)

# Required Know-how

JavaScript or Python programming.

# Recommended Implementation

[Festival](http://en.wikipedia.org/wiki/Festival_Speech_Synthesis_System) can be scripted from the command line simply invoking the `festival` command line tool with the text to be spoken on standard input (`stdin`).

A WAMP app component the provides a procedure for speech output (like `com.example.speak`). When the procedure is called, it will spawn the `festival` command line tool in the background providing the text to be spoken.

The component can publish events for when speaking starts and ends. It can also provide an additional procedure for getting "speech status" (is there anything currently being spoken, when did it start, etc).

The WAMP component can be written in JavaScript using AutobahnJS and run under NodeJS.

The component of course can also be written in Python using AutobahnPython (either on Twisted or asyncio).

In fact, any WAMP supported language that works on the Pi, and that is able to spawn a command line executable could be used.

# Resources

* http://en.wikipedia.org/wiki/Festival_Speech_Synthesis_System
* https://jeffskinnerbox.wordpress.com/2012/11/26/speech-synthesis-on-the-raspberry-pi/
* http://elinux.org/RPi_Text_to_Speech_%28Speech_Synthesis%29
