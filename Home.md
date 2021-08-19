# Improvements to simpPRU
This is a Google Summer of Code 2021 project that builds upon the work done in GSoC 2020 to make programming the PRU easier for beginners with the aim of:
1. add unit tests for every language feature of simpPRU
2. add support for the robotics focussed BeagleBone Blue
3. add the ability to use hexadecimal ints, and support for modulo and bitshift operators in arithmetic operators
4. update the grammar so that control statements (break / continue) can be called inside loops only
5. update the grammar so that return statements can be called anywhere in a function
6. add support for a char/uint8 data type that works with integers
7. add support for C style static arrays
8. add a more flexible for loop with start : stop : increment syntax
9. add the ability to send chars, bools, and arrays to the host through RPMSG framework

This will make the overall language more robust and complete, which will help beginners learning to use the PRU or experienced users prototyping something on the PRU.

## Project Details
* Name: Archisman Dey
* Mentors: Abhishek Kumar, Pratim Ugale, Andrew Henderson
* Organization: BeagleBoard.org
* Proposal Page: [Improvements to simpPRU on eLinux](https://elinux.org/BeagleBoard/GSoC/2021_Proposal/simpPRU_Improvements#Proposal_for_Improvements_to_simpPRU)
* Code: https://github.com/VedantParanjape/simpPRU/pulls
* Project Page: https://summerofcode.withgoogle.com/projects/#4991291718369280 [change this to link to archive later]
* Progress log: https://forum.beagleboard.org/t/weekly-progress-report-thread-improvements-to-simppru/30120
* Introductory Video: https://www.youtube.com/watch?v=-zZ57sqQPSY
* Final Video: [Add Link Here]

## Table of Contents
[add table after writing content]

## What is the PRU?
Texas Instruments’ Sitara AM335x and AM5729 processors are built of several CPUs, including two programmable real-time units (PRUs). These are 200MHz 32-bit microcontroller CPUs with a zero-depth pipeline and single-cycle access to a collection of pins and peripherals optimized for implementing software-defined peripherals. The PRUs don’t have pre-defined tasks in the system and are free from the Linux scheduler, so they are ideal for predictable low-latency tasks, a must-have feature for building quadcopters, 3D printers and balancing robots, just to name a few.

## What is simpPRU?
Developed during GSoC 2020, simpPRU is an intuitive, statically typed and compiled language that transpiles down to PRU C and is then compiled using pru-gcc. It aims to make programming the PRU easier and more beginner friendly by including PRU specific features and offering a one command workflow.

## Brief Overview of Technical Stack of simpPRU
* simpPRU uses flex to generate the lexer and bison to generate the parser.
* A custom code printer was written to convert the generated AST into PRU C, which is compiled into machine code by pru-gcc.
* For communication between the PRU and the host CPU, functions are provided to send and receive messages through rpmsg.
* It exposes access to the GPIO pins of the device by providing digital_write and digital_read functions.

## Contributions
I have divided the list of contributions according to the pull requests I have sent:

### 1. [add print functions and flags useful for debugging and running automated tests](https://github.com/VedantParanjape/simpPRU/pull/12)
#### Merged on July 13th, 2021

#### Things Added
1. --preprocess flag that stops simpPRU after generating the intermediate C code (stored at /tmp/temp.c)
2. -t flag to use stub functions instead of the PRU specific functions (useful for debugging on non-beagle hardware)
3. print() and println() functions while using -t, which can print any int or bool identifier

#### Comments
I have generalised the print functions in a later PR to enable them to print arithmetic or boolean expressions rather than only a single identifier

### 2. [add unit tests for all previously implemented features](https://github.com/VedantParanjape/simpPRU/pull/13)
#### Merged on July 15th, 2021

#### Things Added
1. test files for most of the previously implemented language features, along with their expected outputs
2. a Python script for automated testing that compiles and runs all the tests and matches the outputs with the expected outputs

#### Comments
This caught a bug that prevented the looping variable in for loop from being visible inside the loop, which was later fixed by Vedant Paranjape (maintainer of simpPRU).

