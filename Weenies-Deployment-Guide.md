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

### Step 3: Maven Build
`cd [repository name]`\
`mvn clean install`\

### Step 4: Creating a service file for the project
`cd /etc/systemd/system`\
`nano [repository name].service`\
Paste in:
`[Unit]`
`Description=Java`
`After=network.target`

`[Service]`
`User=ubuntu`
`Restart=always`
`ExecStart=java -jar /home/pi/dev/m22p1-weenies/target/csa-0.0.1-SNAPSHOT.jar`

`[Install]`
`WantedBy=multi-user.target`

## Updating Project

### Script:
#!/bin/bash\
cd ~/dev/[name of repository]\
git pull\
mvn clean install\
mvn spring-boot:run
