# Overview

This is my submission project for the "[Advanced Embedded Linux Development](https://www.coursera.org/specializations/advanced-embedded-linux-development)" specialization by Daniel Walkes hosted on Coursera.

The project is called "**Snake Matrix**". 

## Background and Motivation

Coming from a bare-metal embedded background, I am most interested in learning how a high level operating system like Linux interacts with the micro-processor's external peripherals, from the very bottom (kernel and device driver) to the user space applications.

The AELD course so far has already provided much insight into this. From the course, we know how to build a Linux distribution, how to make a device driver, and how the device driver can be loaded and how to interact with it from user space using system calls.

What I still want to learn by doing this project is: How to interact with external peripherals in a device driver.

## Project Description

The project is going to be to drive an LED matrix display and read 4 buttons and play the classic "[Snake Game](https://en.wikipedia.org/wiki/Snake_(video_game_genre))".

An LED matrix display is a display made up of a grid of LED's. This project will use a basic one that consists of around 8x8 "pixels". 

A stretch goal would be to add sound with a simple buzzer.

## Hardware Diagram

![Hardware Diagram](https://github.com/MarkW250/snake-matrix/blob/main/architecture/hardware_block_diagram.drawio.svg)

## Initial Software Architecture

This project is based on a private project I am working on that demonstrates an architecture of a simple project that can run on different hardware platforms, from baremetal microcontroller, to a laptop, to a single-board computer like a raspberry pi.

![Software Diagra](https://github.com/MarkW250/snake-matrix/blob/main/architecture/software_architecture_peripherals.drawio.svg)

The software diagram is a bit convoluted, but the idea is that there are three main possible configurations here:
1. Building the game for "dev host" (that is, on a PC running mainline Linux). 
    - This will include the "Frame" component and web-server components.
    - This will emulate the display and buttons through a locally hosted web application. It can also be extended to use UART for commands (e.g. the game itself can run on a target, but the buttons and display are "hosted" by the PC, or even vice versa).
2. Building for Raspberry Pi.
    - This is the main target for this project. It will use the same GPIO/SPI/PWM interface as one would for the micro-controller build, but it would use the raspberry pi devices in its implementation.
3. Building for an STM32 micro-controller.
    - This implements will implement the GPIO in a more "raw" and direct manner, as one traditionally does on a micro-controller.
    - This is out of the scope of the AELD project, but included in the architecture as it will be a part of a demonstrator for my own personal use.

## Project Goals

- Implement at least one of the device drivers myself
    - At minimum, implement a basic GPIO input device driver to be used for the button inputs
    - Device Driver sub-stretch goal 1: Implement SPI driver for the display, but can use the ones provided by the Pi distribution
    - Device Driver sub-stretch goal 2: Implement PWM driver for the buzzer, but can use the one provided by the Pi distribution 
- Implement the logic for the most basic form of the snake game.
- The game must be playable using physical buttons and the LED matrix display.
- Stretch Goal: Add the buzzer for sound effects.
- Run the snake application automatically at startup
- Stretch Goal: Host a server on the Pi that can be used to serve requests to get the top score, and reset the top score.

# Target Build System

Yocto will be used as the build system for building the distribution.

CMake will be used for the application (this is what I have experience in).

The device driver may use make or CMake.

# Hardware Platform

Raspberry Pi 5 will be used, which is a [supported platform](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi) in the assignment wiki.

# Open Source Projects Used

At the moment, other than Linux and Yocto (and Raspberry Pi 5 related source for the Yocto build), no open source projects are planned to be used. This may change as the project goes on, in which case this page will be updated.

# Previously Discussed Content

The components and device drivers developed in the course will not be used directly, but will serve as examples for new components and device drivers. 

I will be using the concepts discussed in the course:

- Using Yocto
- Device driver development
- Loading device drivers in startup
- Developing and launching a daemon application on startup

# New Content

I will be diving into interacting with the hardware registers within the device driver code. Wish me luck.

# Shared Material

NA.

# Source Code Organization

Yocto Repository will be hosted [here](https://github.com/MarkW250/aeld-final-project-led-matrix)

The main game logic and application code will be hosted in in a repository [here](https://github.com/MarkW250/snake-matrix)

The device driver for the GPIO (and potentially PWM and SPI) will be [here](https://github.com/MarkW250/raspberry-pi-gpio-device-driver)

# Schedule Page

The schedule page can be found [here](https://github.com/users/MarkW250/projects/2/views/1?groupedBy%5BcolumnId%5D=459003162).