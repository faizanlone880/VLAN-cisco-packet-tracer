# VLAN Network Simulations

Two Cisco Packet Tracer projects for learning and exploring Virtual Local Area Networks (VLANs).

## Project files

- `vlan.pkt` — VLAN network simulation.
- `vlan 2.pkt` — a second VLAN network simulation for additional inspection or comparison.

## About

VLANs divide a switched network into separate logical broadcast domains. Devices in different VLANs generally need a Layer 3 device, such as a router or multilayer switch, to communicate with each other.

Open either project to inspect its topology, VLAN assignments, and switch configuration. Compare the two files to see how their network layouts or settings differ. The exact devices, VLAN IDs, addressing, and configuration are stored in each `.pkt` file.

## Requirements

- Cisco Packet Tracer

## Open a project

1. Download or clone the repository.
2. Open Cisco Packet Tracer.
3. Choose **File → Open** and select `vlan.pkt` or `vlan 2.pkt`.
4. Inspect the topology and switch configuration. Use **Simulation** mode to observe traffic, or **Realtime** mode to test connectivity.

## Suggested checks

- Review which switch ports belong to each VLAN.
- Check the VLAN database and port assignments on the switches.
- Test communication between devices in the same VLAN.
- Test communication between devices in different VLANs and determine whether inter-VLAN routing is configured.
- Compare the two simulations' topologies and configuration choices.

## Notes

These files are educational Packet Tracer simulations, not production network configurations. The behavior depends on the topology and settings saved in each project.
