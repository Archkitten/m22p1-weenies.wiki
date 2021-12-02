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
`git clone (repository link)`\
Repository Link is gotten from **GitHub Main Page > Code > HTTPS > Copy to clipboard**\
Example: `git clone https://github.com/Archkitten/m22p1-weenies.git`

### Step 3: Maven Build
`cd (repository name)`\
`mvn clean install`\
This will create a .jar file, usually located in **/(repository name)/target/(filename).jar**\
The file path will be used in Step 4.\
Running the project manually, this is optional and only for testing if the import succeeded or not: `mvn spring-boot:run`

### Step 4: Creating a service file for the project
`cd /etc/systemd/system`\
`sudo nano (repository name).service`\
Type or copy-paste into (repository name).service:
```
[Unit]
Description=Java
After=network.target

[Service]
User=(system administrator)
Restart=always
ExecStart=java -jar (file path of .jar file)

[Install]
WantedBy=multi-user.target
```
Example of (system administrator): `pi`
Example of (file path of .jar file): `/home/pi/dev/m22p1-weenies/target/csa-0.0.1-SNAPSHOT.jar`

## Updating Project

### Script:
#!/bin/bash\
cd ~/dev/[name of repository]\
git pull\
mvn clean install\
mvn spring-boot:run
