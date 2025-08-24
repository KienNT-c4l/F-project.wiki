# Overview
This page provides an overview  to the AESD Final Project.

# Video Outline

1. An overview of the entire system.
1. Library integration and communication.

Project Demo:
* Server and Client on x86 machine
* Server on x86 and client on arm machine
* Sending Messages from the x86 server to the x86 client 
* x86 client sending ACK back to the x86 Server
* x86 server sending periodic messages to the client
* x86 Server sending a message to the ARM client

# Student Video Demos
Video Link: [Demo]()

# Challenges faced

1. Enormous code base
2. Design challenges for messaging services and packet processor
3. Message routing challenge, identifying the messages from the bytes rcvd.
4. Using modern C++ required a lot of studying/experimenting and then implementation
5. Using CMAKE to build for x86 and ARM platforms.

Key Learning Outcomes

1. A much better understanding of C++
2. Better understanding of IPC
3. Packer formation and Serializing and De-serializing
4. Thread communication 
5. Writing design oriented code
6. Designing object oriented system
7. Building linux image via buildroot for beaglebone
8. Writing efficient code
9. Better understanding of OS conecpts
10. Better networking concepts
