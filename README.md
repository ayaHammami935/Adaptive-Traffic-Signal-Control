# Adaptive Traffic Signal Control – Java TCP/IP

## Project Description
This project aims to develop a distributed traffic light control system using Java and TCP/IP communication.

A central server manages traffic lights on three different routes (A, B, and C), based on the number of vehicles on each route.

## Technologies
- Java
- TCP/IP
- Socket Programming
- Client-Server Architecture

## How It Works
1. Each route sends its vehicle count to the central server.
2. The server analyzes traffic conditions.
3. The route with the highest traffic priority receives the green light.
4. Each route has a minimum and maximum green-light duration.
5. If vehicles finish passing before the green-light duration ends, the system can switch to the next route earlier.
6. An ALL RED phase is activated before changing traffic lights to ensure safety.

## Main Features
- Real-time communication using TCP/IP sockets.
- Centralized traffic management.
- Dynamic green-light duration.
- Traffic-based priority management.
- Safety mechanism using the ALL RED phase.
- Reduced unnecessary waiting time.

## Project Objective
To improve traffic flow, reduce waiting time, and demonstrate how distributed systems and network communication can be used in intelligent traffic management.

## Project Type
Academic Java Distributed Systems Project.
