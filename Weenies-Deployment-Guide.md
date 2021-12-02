# Weenies Deployment Guide

## Initial Setup

### Resources Needed
* Raspberry Pi 3 or higher
* HTMI Cable
* External Monitor
* Keyboard and Mouse
* Ethernet Cable or WiFi USB

### Step 1: Raspberry Pi Necessary Packages
1. sudo apt install default-jdk
1. sudo apt install maven

### Step 2: Import Project from GitHub
1. cd dev
1. git clone [repository link, gotten from Code > HTTPS > Example: https://github.com/Archkitten/m22p1-weenies.git]\

### Step 3: Creating a service file for the Project
1. cd /etc/systemd/system
`cd /etc/systemd/system
create
`

## Updating Project

### Script:
1. #!/bin/bash
1. cd ~/dev/[name of repository]
1. git pull
1. mvn clean install
1. mvn spring-boot:run
