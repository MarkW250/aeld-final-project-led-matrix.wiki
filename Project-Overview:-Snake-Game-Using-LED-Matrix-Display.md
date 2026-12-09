# Overview

TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.

This is my submission project for the "[Advanced Embedded Linux Development](https://www.coursera.org/specializations/advanced-embedded-linux-development)" specialization by Daniel Walkes hosted on Coursera.

The project is called "**Snake Matrix**". 

## Background and Motivation

Coming from an bare-metal embedded background, I am most interested in learning how a high level operating system like Linux interacts with the micro-processor's external peripherals, from the very bottom (kernel and device driver) to the user space applications.

The AELD course so far has already provided much insight into this. From the course, we know how to build a Linux distribution, how to make a device driver, and how the device driver can be loaded and how to interact with it from system calls.

What I still want to learn by doing this project is: How to interact with external peripherals.

## Project Description

The project is going to be to drive an LED matrix display and read 4 buttons and play the classic "[Snake Game](https://en.wikipedia.org/wiki/Snake_(video_game_genre))".

An LED matrix display is a display made up of a grid of LED's. This project will use a basic one that is around 8x8 (can be more or less).

A stretch goal would be to add sound with a simple buzzer.

## Hardware Diagram

**TO BE ADDED!**

## Initial Software Architecture

This project is based on a private project I am working on that demonstrates an architecture of a simple project that can run on different hardware platforms, from baremetal microcontroller, to a laptop, to a single-board computer like a raspberry pi.

**TO BE ADDED!**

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

# Hardware Platform

Raspberry Pi 5 will be used.

# Open Source Projects Used

At the moment, other than Linux and Yocto (and Raspberry Pi 5 related source for the Yocto build), no open source projects are planned to be used. This may change as the project goes on, in which case this page will be updated.

# Previously Discussed Content

The components and device drivers developed in the course will not be used directly, but will server as examples and potentially starting points for new components and device drivers.

# New Content

I will be diving into interacting with the hardware registers within the device driver code. Wish me luck.

# Shared Material

NA.

# Source Code Organization

TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Schedule Page

TBD: Include link to shared schedule wiki page below.