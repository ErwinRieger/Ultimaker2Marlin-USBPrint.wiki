
=====================================
UltiPrint Firmware for Ultimaker 2
=====================================

.. contents::

About
======


This modification of the Ultimaker2 Marlin firmware adds USB SD card storing and USB printing
of Ultimaker2 "UltiGCode" files.

The usual warning: USE AT YOUR OWN RISK - i am not responsible if your printer
goes up in flames ...

This modification add two ways to print UltiGCode:

1. Store a UltiGCode file over USB on the SD card and then print it using the "normal way" with
   the printer menu.

2. Store and Print a UltiGCode file over USB at the same time. The UltiGCode file is transferred to
   the printer and the print is started automatically after after heating up.

Why?
======

Because I want to print directly over USB - and the stock firmware won't let me do this
(i have not found a suitable way, at least).

Even better would be printing directly from Cura or over wireless lan (but
this is another story - maybe OctoPrint together with this modification? ;-))

What's the problem with the existing firmware?
================================================

The Marlin based UM2 Firmware already has the ability to store wnd print GCode files over the 
USB interface. But this doesn't play nice with the so called "UltiGCode" used by UM2 and CURA.
This has two reasons:

1. UltiGCode uses "gcode comments" to store some information. For example it uses a header
   like in the following snippet:

   ::

     ;FLAVOR:UltiGCode
     ;TIME:31        
     ;MATERIAL:74        
     ;MATERIAL2:0         

     ;Layer count: 1
     ;LAYER:0
     M107
     ...


   As we can see, there is some setup code expressed a gcode-comments, to define the used filament for example. 

   Such gcode comments are stripped by the Marlin "get_command()" funktion. On the other hand, tools like "Printrun" also strip 
   gcode comments before they download/print our gcode to the printer.

   So the first reason why we can't use the USB port of the UM2 for storing and printing is that we can't transfer
   ALL the required information in a UltiGCode file to the printer.

2. The UM2 printer normally performs some extra setup steps, contorlled by the GUI code, before printing. The axes and the
   printbed are homed, material and temperature settings are done and the printer is heated up, for example.

   These steps are also missing if we print directly over USB with the stock firmware (some people try to perform these extra steps by
   additional gcode in the input).


USB speed vs Printing speed, the "SD Buffer"
===============================================

To prevent stops or stutter of the printerhead we have to make shure, that there are always enough commands in the "command buffer".
This is also needed for the work of the "Path Planner" built into the UM2 Marlin firmware.

In order to ensure this, we use the so called "SD buffer", a file on the SD card of the UM2 that is opened for writing AND reading
at the same time. This file is used to buffer some amount of gcode data before start printing.

USB download speed is about 5 kb of gcode per second (with the ultiprint.py utility), if the printer is idle or heating up.

If the UM2 is printing, then the **loop()** main function syncronizes the download and the processing of the gcode
commands. First one command is read and stored at the end of the SD file, then one command is read from the SD file and
printed. This gives us a 1:1 download/printing ratio in this case.

That means, it's granted that there are always enough commands to process because the "SD buffer" fills up while the printer is heating up.
After the print starts, the "SD buffer" maintains its lead, since the number of processed and downloaded commands is the same on average.

For example: The heating phase on my UM2 is about 200 seconds if it's cold - enough to store about 1Mb of gcode data before the
print starts.

Many smaller print files are fully downloaded before the printer reaches it ready state and starts printing.

.. Note:: The "SD buffer" is realized by openeing the printfile in the "O_RDWR" read-and-write mode.


Usage
=====


Here are the more technical aspects of the usb print usage, see **ultiprint.py_** if you just want to try it out.

8.3 Filename convention
----------------------------

The current implementation supports the 8.3 dos filename convention only. This must be respected when using the **M28** or the **M623** gcode
command to store or print a file.

This is not a problem with the **ultiprint.py** utility at the moment, as it uses a hardcoded filename (USB.G).

Preprocess CURA/UltiGCode
----------------------------

The cura generated gcode contains a very long comment line (>2000 characters) at the end of the file, something like that:

    ``;CURA_PROFILE_STRING:eNrtWFFv2zYQfjWC/Yh73LDGk2S7aWvopV2Sl7YokAxL8yLQEm1zkUSBpGI7gf/7...``

This is way to long for the UM2 firmware, because the buffer for one command is only 96 characters wide. So this line has to be cut down or removed 
before dowloading it to the UM2.

The **ultiprint.py** utility cuts this long lines to a lenght of 80 characters.

UM2 Display
-------------

.. Note:: The UM2 displays a message "Printing with USB..." while storing a file on the SD card over USB. This is a bit misleading, but that's the way it is, currently. This should be changed to "USB communication activ..." or something
    like that.

When printing over USB is started, there will be this "Printing with USB" dialog, too. After a few seconds a new menu screen apears with the
message "Waiting for <file>" and a five seconds countdown.
Finally the normal UM2 dialogs appear, like "Heating up" and "Printing" and so on. From this point on it is like a normal print from SD card.

DOWNLOADS
==========


UltiPrint 14.11-RC8-UP1 firmware based on 14.11-RC8 original firmare: ibriger.de...

ultiprint.py utility: ibrieger.de...

Implementation details
===========================

SD Buffer file in O_RDWR mode
-----------------------------

To write and read to a file at the quasi same time we must open it with the **O_RDWR** mode.

The used **SDFat library** had the needed read/write mode already. The Marlin **CardReader** was extended/rewritten to use this
mode when opening a file for writing and to allow to open a file twice (first for writing, then for reading).

    * OpenFile() opens the file on the SD card with mode **O_CREAT | O_APPEND | O_RDWR | O_TRUNC**.
    * OpenFile()/closeFile(): were modified to count the open and close calls in the new **opencount** attribute. The
      file is closed if opencount reaches zero.
    * The write() operations of CardReader did not need to be modified because of O_APPEND. Every write appends its data
      to the end of the file.
    * The read() operations have been modified to seek to the readposition on every call. This is neccessary because the
      write operations move the fileposition to the end of the file.
       
 
New gcode command M623
-----------------------------

This is used like **M23** to start printing a file on the SD card. The difference is, that the print is startet from "gui land" 
and not from "marlin land".
The gui is triggered by the new variable **fnAutoPrint**. This string is used to transport the filename to print to the GUI.
The gui code can then do it's additional things like evaluation of the UltiGCode header, material settings, initial movements, heatup
and so on before the start of the print.

.. Note:: **M23** can't be used here, because it skips this additional steps. Not only it would not give the expected results, it is 
    even dangerous.

The order of gcode commands is like this for SD card store:

    * M110 to set the line number
    * M28 <filename> to open file for writing
    * Sequence of gcode commands - the file content
    * M29 to close the file 

The following example stores a smal and usless gcode file onto the UM2 SD card:

::

    # echo "M105" > /tmp/example.gcode

    # ./ultiprint.py /dev/ttyACM0 store /tmp/example.gcode 
    ...
    Got Required reply:  echo:SD card ok

    Sending:  N0 M110*35
    Got Required reply:  ok

    Sending:  N1 M28 usb.g*21
    Reply:  Writing to file: USB.G
    Reply:  openfile(USB.G), opencount:  1
    Got Required reply:  ok

    Sending:  N2 M105*37
    Got Required reply:  ok

    Sending:  N3 M29*27
    Reply:  closefile(USB.G), opencount:  0
    Got Required reply:  Done saving file.
    ...


To print a file, only one additional command is needed: **M623 <file>** to tell the UM2 guicode to print the file.

    * M110 to set the line number
    * M623 <filename> to trigger gui code and to start print
    * M28 <filename> to open file for writing
    * Sequence of gcode commands - the file content
    * M29 to close the file 

Example of a printsequence with another useless printfile:

::

    # cat /tmp/example.gcode
    ;FLAVOR:UltiGCode
    ;TIME:31
    ;MATERIAL:74
    ;MATERIAL2:0
    ;Layer count: 1
    ;LAYER:0
    M105

    # ./ultiprint.py /dev/ttyACM0 print  /tmp/example.gcode
    ...
    Got Required reply:  echo:SD card ok

    Sending:  N0 M110*35
    Got Required reply:  ok

    Sending:  N1 M623 usb.g*40
    Got Required reply:  ok

    Sending:  N2 M28 usb.g*22
    Reply:  Writing to file: USB.G
    Reply:  openfile(USB.G), opencount:  1
    Got Required reply:  ok

    Sending:  N3 ;FLAVOR:UltiGCode*18
    Got Required reply:  ok

    Sending:  N4 ;TIME:31*76
    Got Required reply:  ok

    Sending:  N5 ;MATERIAL:74*82
    Got Required reply:  ok

    Sending:  N6 ;MATERIAL2:0*80
    Got Required reply:  ok

    Sending:  N7 ;Layer count: 1*73
    Got Required reply:  ok

    Sending:  N8 ;LAYER:0*36
    Got Required reply:  ok

    Sending:  N9 M105*46
    Got Required reply:  ok

    Sending:  N10 M29*41
    Reply:  closefile(USB.G), opencount:  0
    Got Required reply:  Done saving file.
    ...
    Reply:  openfile(USB.G), opencount:  1
    Reply:  echo:enqueing "G28"
    Reply:  echo:enqueing "G1 F12000 X5 Y10"
    Reply:  ok
    Reply:  Done printing file
    Reply:  echo:0 hours 0 minutes
    Reply:  echo:enqueing "M84 X Y Z E"
    Reply:  ok
    Reply:  echo:Unknown command: ""
    Reply:  echo:enqueing "G92 E127"
    Reply:  echo:enqueing "G1 F1500 E0"
    Reply:  echo:enqueing "G28"
    Reply:  echo:enqueing "M84"



Lcd_update() hook
-----------------------------

UltiLCD2.cpp::lcd_update() was used as a hook to integrate the usb printing into the UM2 gui code.

This function is called regularly from loop() and is the main handler for the GUI code of the UM2.

Here we added the following new steps:

    * Check if **fnAutoPrint** variable is set. If it's set, do the steps:
      + Display a new waiting dialog (lcd_menu_autoStart).
      + Wait five seconds for the appearence of the printfile on the SD card.
      + The print is started by calling **printSelectedFile()**.
      + Unset **fnAutoPrint** to prevent a additional print or a print loop.
    * From now on the print job works like if it was started through the gui - it can be stopped/paused/modified like any
      other printjob from SD card.
    * This steps are done only if the main-menu of the UM2 is visible, to be sure the UM2 is not printing already.





Loop(), get_command() and process_commands()
----------------------------------------------

The function get_command() was split into two separate functions: **get_command_sd()** for reading from SD card and
**get_command_usb()** for reading from the serial port.

There are two reasons for this change (at least):

    * Get_command() was big and complicated.
    * The data read from the serial port was stored directly into the "command ring buffer". This is okay when printing and SD card
      storing are separated processes. But if you want to print and store at the same time, then you must separate theese buffers
      also.

Other changes
----------------

Several other changes were made that are not directly related to usb printing:

    * Disabled the **MSerial.checkRx()** call in the stepper code (don't know if its called ever). Because i think its no a good idea to
      poll the serial uart while using interrupt mode at the same time.
    * Removed some useless pointer arithmetic:
      ::

        &cmdbuffer[bufindr][strchr_pointer - cmdbuffer[bufindr]]

        is the same as:

        strchr_pointer
    * "SD card logging"/M928 code in **loop()** is currently disabled - don't know what it is and if it's needed


Todo/nice to have
==================

    * UM2 display: change "Printing with USB..." to something more meaningfull.
    * Cura integration: print directly from cura over usb.
    * OctoPrint integration: print UltiGCode over wireless lan.
    * Technical detail: Cardreader.cpp: open/close: check, if it's the same filename.

MarlinSimulator
================

I have done some work on the MarlinSimulator:

    * Compile and run it under Linux operating system
    * Added a linux 'pseudo terminal' to the serial emulation component. With this we can test serial communication to the running Ultimaker2 simulation by opening /dev/pty/<number>.

The code is ot cleaned up yet and there is not much documentation.

See here: MarlinSimulator_








erwin.rieger from ibrieger.de





.. _MarlinSimulator : Marlin-Simulator
.. _ultiprint.py : UltiPrint.py-Utility









