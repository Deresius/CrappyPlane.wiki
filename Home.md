# Welcome To The CrappyPlane Wiki!

This wiki will document the requirements and manual testing for each component of the CrappyPlane game.

## Description

Similar to FlappyBird, use the space bar to see how far you can go before colliding with a hot air balloon or the ground. Use 'R' to restart the game at the Game Over screen.

## Installation Details

CrappyPlane is currently available in a debug build only.

### Required Software:
* Install Java 9 (http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html).
* Get Eclipse IDE for Java Developers (http://www.eclipse.org/downloads/eclipse-packages/).
* Import the CrappyPlane project into Eclipse.
* Install PyDev (within Eclipse select help->Eclipse MarketPlace, then search for and install PyDev).
* Install ZeroMQ 4.0.4 (http://zeromq.org/intro:get-the-software).
* Install the Python bindings for ZeroMQ (From cmd line 'pip install pyzmq' OR see http://zeromq.org/bindings:python for more instructions).
* Import the Service Visit Server Project into Eclipse.
* (Optional) Import the ZeroMQ Samples project into Eclipse.

NOTE: You may need to specify zmq as a builtin to avoid Eclipse indicating (false-positive) build errors due to failing to find certain zmq items (e.g., zmq.REQ). Within Eclipse select Window->Preferences->PyDev->Interpreters->Python Interpreter->Forced Builtins->New and add zmq.