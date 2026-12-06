# Cybersecurity Homelab

Hi! I am **Sebastián Álvarez López**, a Cybersecurity Engineering student at Universidad Politécnica de Yucatán (UPY), Mexico.

This repository is my personal cybersecurity lab. I build it at home, step by step, to practice real skills: networks, firewalls, a small SOC, Active Directory and IoT security. I also write my own tools in Python.

## Hardware

| Device | Use |
|---|---|
| PC (Intel i7-13620H, 16 GB RAM) | Main host with VirtualBox |
| Laptop (8 GB RAM) | Attacker machine with Kali Linux (planned) |
| M5StickC Plus (ESP32) | IoT security projects |

## Lab network

All lab machines are in an isolated network (`lab-lan`, `192.168.10.0/24`). A pfSense firewall protects it and blocks access to my home network.

## Phases

| Phase | Topic | Status |
|---|---|---|
| [01 - Lab base](01-lab-base/) | pfSense firewall, isolated network, Kali Linux | Done |
| 02 - SOC | Wazuh, Sysmon, Suricata, detection rules | Next |
| 03 - Active Directory | Attack and defense of a Windows domain | Planned |
| 04 - IoT (M5Stick) | Physical sensor to SOC, firmware analysis | Planned |
| Jarvis | My own voice assistant in Python | Planned |

## Rules I follow

- I only test systems that I own, inside my lab.
- I document every step with screenshots.
