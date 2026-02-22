# Micropython Basics

## Introduction
Hello everyone! It's the protofox. I have always wanted to put together a series of tutorials to get someone familar with using microcontrollers. A microcontroller is a small computer on a single chip designed to manage a specific task. They usually have a variety of inputs and outputs to take in data from their surroundings and interact with the world around them. Their behaviour is preprogrammed using code.

These devices are versatile and allow you to build projects that at first seem rather daunting. All you need is a microcontoller, some accessories and a computer. This tutorial will show you some simple building blocks (lessons) and teach you some basic programming and electronics skills you will need to understand and execute on your ideas.

1. [Introduction](#introduction) - What this is an why should you care?
2. [Setup](#setup) - Setting up your computer and work environment to start using your microcontroller.
3. [Lessons](#lessons) - A series of short exercises to get you familar with your microcontroller.
4. [Project](#project) - Build a project of your own choosing, or follow along as I make a micro-railway crossing.
   
So let's begin :)

## Setup

### Prerequisites
I wrote this tutorial with the assumption that you don't have any programming or electronics experience. And that's okay! Programming microcontrollers is a great way to dive into programming and electronics in an interactive way. Microcontroller code is also quite short, breaking up problems into well contained tasks. However you will need to be comfortable using a computer. Any computer will do, but this guide will be written assuming you are using a Windows machine.

To follow along with this tutorial, you will need the following:

* A computer: One capable of running the [Thonny IDE](https://thonny.org/), the computer interface we will be using to interact with our microcontroller
* A microcontroller: In this tutorial I will be using the ESP32-C3 mini development board (our microcontroller)
* A USB Type C Cable: Required to connect the microcontroller to the computer

* Accessories: Microcontrollers require electronic components to function. I have provided a basic list below
  
  Circuit Basics:
   - Solderless breadboard: This board allows you to easily connect components to your microcontroller and prototype circuits
   - Resistors: These components allow you to control the flow of current and are required for the proper functioning of some components below
   - Jumpers: Wires! Required to connnect components and make circuits
     
   Inputs and Outputs
   - LEDs: Lights! These serve as basic outputs to indicate either ON or OFF
   - Switches: These physical inputs let you control your microcontroller with a button
   - Servo: These specialized motors can adjust position based on your input
   - Buzzer: Like the LED, these serve as another basic output for your system
   - Photoresistor: These are specialized sensors that allow your system to detect changes in light

### Step 1: Setting up Thonny

The first step is to set up the computer we will be using to communicate with our microcontroller and send it code. To do this we will use [Thonny IDE](https://thonny.org/). I suggest using the portable installer link [here](https://github.com/thonny/thonny/releases/download/v4.1.7/thonny-4.1.7-windows-portable.zip). To make this tutorial easy, I will put this and everything else in a folder on my desktop named "code". To run Thonny IDE, click "thonny.exe" in the folder.

### Step 2: Testing, Testing, 1-2-3 (Confirming your Setup)

Now that we have the tools that we need, let's confirm that the computer successfully talks to the microcontroller. Perform the following steps:

1. Plug in the microcontroller into the computer using a USB Type-C cable **IMPORTANT NOTE** Keep the microcontroller in the breadboard to prevent shorts
2. Open up Thonny and go to Tools>Options>Interpreter
3. Under the "Which interpreter should Thonny use for running your code?" option (first option), select MicroPython (ESP32)
4. Under the "Port or WebREPL" option (about half way down), select your microcontroller (there should be an option that ends in PORT X (X will differ)
5. Press OK
6. At the bottom left of the Thonny window, there should be a label with the port that you selected in the previous step.
7. Finally to test your setup, type help() in the shell window at the bottom of the program.
8. If you see text, the computer has sucessfully connected to the microcontroller.
   
Now that you have confirmed that you can communicate with your microcontroller, we can move onto the lessons!
