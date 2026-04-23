# SDN-Based Access Control System

## Problem
Control communication between hosts using SDN controller.

## Tools Used
- Mininet
- POX Controller
- OpenFlow

## Topology
Single switch with 3 hosts:
- h1
- h2
- h3

## Logic
- h1 ↔ h2 → Allowed
- h1 ↔ h3 → Blocked

## How to Run

### Start Controller
cd ~/pox
./pox.py log.level --INFO access_control

### Start Mininet
sudo mn --controller=remote --topo=single,3 --mac

### Test
h1 ping h2
h3 ping h1

## Output
- Allowed traffic works
- Blocked traffic fails
- Flow table shows rules

## Author

Mythri B H
