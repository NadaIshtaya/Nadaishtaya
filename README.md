# Containerlab Network Project

## Description
This project creates a simple network topology using Containerlab and Docker.

## Nodes
- client1
- client2
- server

## IP Addresses

client1:
10.0.1.11

server:
10.0.1.100
10.0.2.100

client2:
10.0.2.12

## Deployment

Run:

sudo containerlab deploy -t lab.clab.yml

## Tests

Client1 to Server:

ping 10.0.1.100

Client2 to Server:

ping 10.0.2.100

Client1 to Client2:

ping 10.0.2.12

## HTTP Test

Server HTTP service:

port 8080
