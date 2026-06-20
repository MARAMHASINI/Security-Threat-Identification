# Security Threat Identification

## Overview

This project demonstrates security threat identification using Kali Linux and Metasploitable2 in a virtual environment. The objective was to perform reconnaissance, identify open ports and services, analyze network traffic, and document potential security threats.

## Tools Used

* Kali Linux 2024.1
* Metasploitable2
* VMware Workstation
* Nmap
* Wireshark

## Methodology

### 1. Environment Setup

* Configured Kali Linux and Metasploitable2 virtual machines.
* Verified connectivity between the systems.

### 2. Reconnaissance

Performed network scanning using:

nmap -sS -sV -O 192.168.108.130

### 3. Network Traffic Analysis

Captured HTTP traffic using Wireshark and analyzed communication between Kali Linux and Metasploitable2.

### 4. Threat Identification

Identified exposed services such as:

* FTP
* Telnet
* MySQL
* PostgreSQL
* VNC
* IRC
* Apache Tomcat

## Results

Multiple vulnerable services and open ports were discovered. HTTP traffic analysis confirmed unencrypted communication between the systems.

## Conclusion

The experiment successfully demonstrated reconnaissance, traffic analysis, and security threat identification techniques in a controlled environment.

## Author

Maram Hasini
Computer Science and Engineering
RMK Engineering College
