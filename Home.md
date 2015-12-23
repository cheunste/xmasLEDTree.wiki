# xmasLEDTree

Work in progress....


1. [Introduction](#introduction)
2. [How To Use](#how-to-use)
3. [Design Details and Design Changes](#design-details-and-design-changes)
4. [To-Do](#4to-do)
    * [Schematic](#schematic)
    * [Android App](#android-app)
    * [Raspberry Pi](#raspberry-pi)
    * [Microcontroller](#micocontroller)

##Introduction

This is the github page for the LED Christmas Tree project shown in XXXXXXXXXXXXXX. The LED Christmas Tree is a project that is inspired by the [LEDmas Tree by HNTE] (http://www.hownottoengineer.com/projects/ledMAS.html).

Unlike HNTE's  LEDmas Tree, this version is significantly smaller, fewer LEDs, play music, can be controlled by a user via an android app and has a spectrum analyzer animation mode that lights up LEDs based on the music that's playing.

The entire project contains five separate parts

1. The "tree" itself, which contains all the LEDS and the acrylic glass.
2. The raspberry pi, which is used to play music user have stored on it and receive command from the Android app.
3. The audio amplifier and filter circuit, which is used to amplifier the sound wave from the raspberry pi and to limit frequency to 10kHz.
4. The microcontroller circuit, used as both a spectrum analyzer and to light up LEDs.
5. The Android app, used to give user some interaction such as playing/pause music or changing animation mode.

The "tree" itself is built from acrylic glass, a pvc pipe and a block of wood. Each base (or level) of the "tree" is cut from a sheet of acrylic glass into six squares of various lengths each containing four strips of WS2812 LEDs hooked in series.

##How To Use

Note: This assumes the circuit have already been built.

1. Clone repository
`    git clone https://github.com/cheunste/xmasLEDTree
`
2. Set up a static IP address for the raspberry pi. Make sure port 9000 is open or change the port.  
3. Load music onto the raspberry pi and in the musicManager.py file located in the piServer folder, set the musicPath varible to your music directory.  
4. Open up android studio, and open up the LEDTreeApp project. In the MainActivity.java file, set address variable in the doInBackground() method to the IP address of the raspberry pi. If you changed the port in step 3. you need to change the port as well

5. Build the LEDTreeApp project and load the apk file to your android device.  
6. Open up MPLAB and load the LEDController.X project.  
7. Flash the pic18f microcontroller.  
8. Hook up the connection for the raspberry pi to the microcontroller circuit shown in Schematic 1.  
9. SSH into the rapsberry pi and start up the httpServer.py file by using `sudo nohup python httpServer.py`.  

##Notes and Requirements

###1. Android app
**Requirement:**  
Android studio  
An Android smartphone

**Notes:**  
The IP Address the android app uses to find the raspberry pi server is hard coded. You need to know the IP address of the raspberry pi server and entered it in the app.  

Technically, the Android app is not really needed since commands are sent using HTTP and as long as there is a computer on the same network as the raspberry pi, you can send it from a computer instead. [See the raspberry pi section for more details](#2-raspberry-pi).

###2. Raspberry Pi

**Requirement:**  

[cherrypy] (http://www.cherrypy.org/)  
[pygame] (http://pygame.org/hifi.html)  
[GPIO] (https://pypi.python.org/pypi/RPi.GPIO)  

**Notes:**  
The folderPath variable needs to be changed in the musicManager.py file to your music folder path on the rapsberry pi  

Start the server by performing 'sudo python httpServer.py'. Need to do this because of threading and GPIO usage requires sudo.  

GPIO pins can be changed in the gpioManager file and GPIO pins use BCM notation. Refer to the following [post for 
more information] (http://raspberrypi.stackexchange.com/a/12967)  

The three files, musicManager.py, gpioManager.py and httpServer.py needs to be in the same directory.  

**Commands:**  
The raspberry pi servers accepts the following commands in JSON format:  
Animation commands:  
* {"BOUNCE":X}
* {"SPECTRUM":X}
* {"RGSTRIPS":X}
* {"RGLEVEL":X}
* {"RANDOM":X}
* {"RING":X}
* {"SOUND":X}
* {"LED":X}  
Where X is either 0 (off) or 1 (on)  

The following shows an example of how to send commands from another computer to the raspberry pi using python and the [requests library](http://docs.python-requests.org/en/latest/). The following example assumes the raspberry pi server is running.  

`import requests as r
#url is the raspberry pi's ip address.
url="http://192.168.1.123"

#jsonData can be any of the commands mentioned above.

#Pauses sound
jsonData={"SOUND":0}
r.post(url,jsonData)


#Play sound
jsonData={"SOUND":1}
r.post(url,jsonData)

#Change animation to Ring
jsonData={"RING":1}
r.post(url,jsonData)
`
###3. Microcontroller
**Requirment:**  

MPLABX

A PIC18F46k80 microcontroller. 

**Note:**  
FFT code and audio circuit is based off of [Simon Inns' real time audio spectrum analyzer project](waitingforfriday.com/index.php/Real-Time_Audio_Spectrum_Analyser). However, Simon uses a 10 bit ADC while the PIC18F46k80 uses a 12 bit ADC. 

The FFT code does not seem to be accurate with higher frequencies (over 5kHz). Due to multiplying 12 bit integers, this could be a result of overflows.

Since the microcontroller is responsible for both the FFT calculation and lighting up the LEDs, the LEDs lights up slower then the sound play.

Certain pins on the chip are reserved for sending signal to the WS2812 LEDs. Changing this will require significant change in code.

Certain pins on the chip are used to hook up to the raspberry pi. These are used to activate certain animations. If you want to use different pins, you can change it in the main.c file. 

Other methodologies such as I2C or UART is not used to communicate between the raspberry pi and the microcontroller since they require an interrupt implementation on the microcontroller. Through trial and error, I notice that interrupting the WS2812 LED usually results the LED interpreting it's input signal as a high and will result in the brightest setting for ALL LEDs on the strip. This is bad since it results in a large amount of power consumption for an unintentional action and the bright light emitted from the LED can hurt your eyes.

##Design Details and Design Changes
As mentioned earlier, this project is based off of HNTE's LEDmas Tree, but I wanted to play music at the same time (in HNTE's youtube video, it looks like the music is just added on). I decided to add a spectrum analyzer because I wanted a way to visualize sound. 

The original design for this LED Christmas Tree allows a user to use an app to select music, send the music to the Christmas tree and a microcontroller generates lights based on Fourier analysis from the audio wave. However, this turned out to be significantly time consuming and cutbacks were made.

Originally, each LED Strip was suppose to be controlled individually by the microcontroller, however, this turned out to be impossible with a single PIC chip. The reason for this is because the WS2812 have incredibily strict timing and referencing pins using decision statements takes a significant amount of time. 

For example, If there are 24 separate strips of LED, and you need to generate a certain LED pattern on a certain strip, there needs to be some sort of decision statement (if-statements, case-switch, bitwise, etc.) to decide what strip to send to. If there are 24 cascaded if-statements the earlier if-statements can be referenced quicker than the latter if-statements meaning LED strips in latter if-statements will produce unexpected results due to timing. This is probably why in the many WS2812 examples, there is only one pin that's a constant reference. However, using a simple if-else statment on a single port allows me to control two sets of LED strips without any issues.

Although this could be solved by using multiple microcontrollers, I wanted my design (both raspberry pi and the microcontroller) to fit in a small box and I couldn't design the circuit with multiple micrcontrollers without going over the limits of the box. While this could be possible by using a PCB (Printed Circuit Board) due to chemical storage reasons, I could not make a PCB. As a compromise, all the LEDs strips on a base is hooked up in series. 

In addition, since the PIC microcontroller handles both the LED lighting and performs the Fourier analysis needed for the spectrum analyzer part, the LEDs in spectrum mode is slower than the music playing.

The raspberry pi was originally going to be used as a middleman whose purpose is to take in an audio signal the user sends from the Android app (via bluetooth) and send it to the audio circuit. This was changed so that the music is stored on the raspberry pi itself and the user can not choose music and have limited control through the android app (only change animation, pause/play music). In addition, communication between the raspberry pi and android is now handled through HTTP and data is send in the form of JSON. The main reason for this change is because Android development is significantly time consuming and complex.


###4.Improvements

While the project is completed and everything does work, there could be some improvement and optimizations in all aspects of the project.  

####Schematic
-There needs to be more research on the gain. Currently it is maxed out at 200 for Fourier analysis, but in theory, it the gain shouldn't be maxed out. As a result of this, if a low impedance speaker is attached, then the LM386 will overheating. 

-A gain of 20 will do just fine for hearing, but more capacitors are needed to attach in series with the speaker to remove static noises. Also, some way to control volume through software is needed.

-The original design from Simon Inns, instead of a speaker, Simon uses another audio jack to send the audio output to an external circuit. Perhaps I should consider doing the same?

####Android App


-Make it so that the IP Address of the Raspberry pi can be entered by user in a text box as opposed to hard coding it. You can have a default IP in the text box if you want.

-Integrate Material Design with green, red or something with Holiday theme color.

-Do something about the buttons. They look awful.

-Add audio control (only doable once audio hardware have been figured out).

-The bits in the "Lights" section needs to be flipped. Currently "ON" is for turning off the lights and "OFF" is for turning it on. 


####Raspberry PI
-Move away from pygame and to something that is actually meant for playing music. Currently, there is no way I can think of to skip music.

-There is a way to control volume, but due to the current design, maxing out the volume on both the raspberry pi and pygame still produces a soft sound.

-Fix bugs in relation with activation timing.

-Raspberry pi does not seem to shut lights off when outside of activation time. Not sure if this is microcontroller problem or what.

###Micocontroller
-Figure out why certain animation modes are not activated when pi turns on correct pin. Did you forget to disable something?

-clearAllLED() only works for the top half of the tree. Everything in base 6, 5, and half of four are still lit

-In the stripAnimation.c file, there needs to be a better way to implement the colorSelection function. Currently, it does work, but as a result of how it is implemented, the maxColorChoices and minColorChoices needs to be hard coded.

-I am still debating whether there needs to be more color, or less color options.
