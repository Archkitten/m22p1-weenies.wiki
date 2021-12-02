# Weenies Deployment Guide

## Initial Setup

### Resources Needed
* Raspberry Pi 3 or higher
* HTMI Cable
* External Monitor
* Keyboard and Mouse
* Ethernet Cable or WiFi USB

### Step 1: Raspberry Pi Necessary Packages
`sudo apt install default-jdk`\
`sudo apt install maven`

### Step 2: Import Project from GitHub
`cd dev`\
`git clone [repository link]`\
Repository Link is gotten from **GitHub Main Page > Code > HTTPS > Copy to clipboard**\
Example: `git clone https://github.com/Archkitten/m22p1-weenies.git`

### Step 3: Creating a service file for the Project
`cd /etc/systemd/system`

## Updating Project

### Script:
#!/bin/bash\
cd ~/dev/[name of repository]\
git pull\
mvn clean install\
mvn spring-boot:run
