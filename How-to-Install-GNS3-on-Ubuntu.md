****# **# How to Install GNS3 on Ubuntu******

**## ## Overview**

This guide explains how to install and configure GNS3 on Ubuntu 24.04.

### ## Requirements

Test CLI
```bash
apt update
```

Before starting, ensure that you have:

* Ubuntu Server or Ubuntu Desktop
* Internet connection
* Administrator or sudo access
* Minimum recommended CPU and RAM resources

Before installing anything, run updates and run some check:

Open the terminal and run:

## ## Step 1: Update the System
```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```
After reboot, run the following commands:

```bash
lsb_release -a
```

Check the Python version:
```bash
python3 --version
```
GNS3 version 3.x requires Python 3.9 or later.

Also check that your root filesystem is writable:
```bash
mount | grep ' / '
```
Then test:
```bash
sudo touch /opt/testfile
sudo rm /opt/testfile
```
If this test fails, stop and fix the filesystem issue before continuing.


## ## Step 2: Install Required Dependencies

Install the required packages:

```bash
sudo apt install -y python3 python3-pip
```

## ## Step 3: Install GNS3
Install required basic packages

Run:
```bash
sudo apt install -y \
curl \
wget \
software-properties-common \
ca-certificates \
gnupg \
python3 \
python3-pip \
python3-venv \
python3-setuptools
```
Check Python again:
```bash
python3 --version
```
You should have Python 3.9 or newer for GNS3 3.x.

Add the GNS3 Version 3 repository
Add the GNS3 PPA:
```bash
sudo add-apt-repository ppa:gns3/ppa-v3 -y
```
Update the package list:
```bash
sudo apt update
```
Before installing, check what version is available:
```bash
apt-cache policy gns3-server
```
Look for version 3.0.3.
If 3.0.3 is available, install that version explicitly:
```bash
sudo apt install gns3-server=3.0.3*
```
If Ubuntu reports that the exact package name/version syntax is different, run:
```bash
apt-cache madison gns3-server
```
This will show the available versions.
Do not proceed by blindly installing a different version if your goal is specifically 3.0.3.
The official GNS3 installation documentation supports installing GNS3 Server through the Ubuntu-based GNS3 repositories.

Install GNS3 dependencies
Install the major dependencies needed for network labs:
```bash
sudo apt install -y \
dynamips \
vpcs \
ubridge \
qemu-kvm \
qemu-utils \
libvirt-daemon-system \
libvirt-clients \
bridge-utils \
wireshark
```
GNS3 uses components such as:
* uBridge — connects nodes together
* Dynamips — runs traditional Cisco IOS images
* VPCS — provides lightweight virtual PCs
* QEMU/KVM — runs many virtual appliances
* libvirt — supports certain networking functionality
* Docker — optional for container-based appliances.

Check VPCS:
```bash
vpcs -v
```
Do not manually copy an old VPCS binary into /usr/local/bin, as it can override the properly installed version.
Check which VPCS executable GNS3 will find:
```bash
which vpcs
```
Then
```bash
vpcs -v
```
Install Docker correctly
If you plan to run Docker appliances in GNS3, install Docker:
```bash
curl -fsSL https://get.docker.com | sudo sh
```
Check:
```bash
docker --version
```
Add your current user to the required groups:
```bash
sudo usermod -aG docker,ubridge,kvm,libvirt,wireshark $USER
```
Then reboot:
```bash
sudo reboot
```
After logging in again, verify:
```bash
groups
```
You should see relevant groups such as:
docker
ubridge
kvm
libvirt
wireshark

Test Docker without sudo:
```bash
docker ps
```
If this works, your Docker permissions are correctly configured.
The official GNS3 Linux documentation similarly recommends adding the user to groups including ubridge, libvirt, kvm, wireshark, and docker.

Create a dedicated GNS3 user
For a server installation, I recommend using a dedicated account:
```bash
sudo adduser gns3
```
Add it to the required groups:
```bash
sudo usermod -aG docker,ubridge,kvm,libvirt,wireshark gns3
```
Verufy
```bash
id gns3
```
The GNS3 daemon documentation and server project recommend using a dedicated GNS3 user for daemon/service deployments.

Find the GNS3 server executable
```bash
which gns3server
```
You should get something similar to:
/usr/bin/gns3server

Check the version:
```bash
gns3server --version
```
You should see:
3.0.3

If you do not see version 3.0.3, stop here before creating the service.

Create the GNS3 configuration directory
Create:
```bash
sudo mkdir -p /opt/gns3/.config/GNS3
```
Set ownership:
```bash
sudo chown -R gns3:gns3 /opt/gns3
```
The GNS3 server searches several locations for its configuration file, including:
$HOME/.config/GNS3/gns3_server.conf
and system-wide locations under /etc/xdg/GNS3.

Create the configuration:
```bash
sudo nano /opt/gns3/.config/GNS3/gns3_server.conf
```
Use:
```bash
[Server]
host = 0.0.0.0
port = 3080
```
Save with:
```bash
Ctrl+O
Enter
Ctrl+X
```
Then:
```bash
sudo chown gns3:gns3 /opt/gns3/.config/GNS3/gns3_server.conf
```
Important about JWT

Because you previously received a JWT secret key not configured error, do not randomly add JWT settings unless your particular 3.0.3 build requires them.
First start the server and inspect the actual error. If authentication/JWT is required by your installation, we should configure it based on the exact error message and the 3.0.3 configuration syntax rather than guessing.

## Test GNS3 manually first
Before creating a system service, test it manually.
Switch to the GNS3 user:
```bash
sudo su - gns3
```
Start:
```bash
gns3server
```
If successful, you should see output indicating that the server is listening on port 3080.
From another terminal or browser, test:

http://SERVER-IP:3080

The official documentation states that the Web UI is bundled with the GNS3 server and is normally accessed using port 3080 when the server uses the default host and port.
You can also test from the server itself:

```bash
curl http://127.0.0.1:3080/v2/version
```
If working, you should receive JSON information about GNS3.
Do not continue until this works.
Stop the manually running server with:

Ctrl+C

Then exit:
```bash
exit
```

## Create a systemd service
This ensures GNS3 starts automatically after a reboot.
Create:
```bash
sudo nano /etc/systemd/system/gns3.service
```
Add:
```bash
[Unit]
Description=GNS3 Server
After=network.target docker.service
Wants=docker.service

[Service]
Type=simple
User=gns3
Group=gns3
WorkingDirectory=/opt/gns3
Environment=HOME=/opt/gns3
ExecStart=/usr/bin/gns3server --host 0.0.0.0 --port 3080
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Check the executable path first with:
```bash
which gns3server
```
If the path is different, change this line:
ExecStart=/usr/bin/gns3server --host 0.0.0.0 --port 3080

Save the file.
Reload systemd:
```bash
sudo systemctl daemon-reload
```
Enable GNS3 at boot:
```bash
sudo systemctl enable gns3
```
Start it:
```bash
sudo systemctl start gns3
```
Check its status:
```bash
sudo systemctl status gns3
```
You want:
Active: active (running)

Check port 3080
Run
```bash
sudo ss -ltnp | grep 3080
```
You should see GNS3 listening.
Also test locally:
```bash
curl http://127.0.0.1:3080/v2/version
```
Configure the firewall
If UFW is enabled:
```bash
sudo ufw allow 3080/tcp
```
Check:
```bash
sudo ufw status
```
The GNS3 daemon documentation specifically notes that TCP port 3080 may need to be allowed through the firewall.

Open the Web Interface
From your Windows PC, open Firefox or Chrome and go to:

http://YOUR-GNS3-SERVER-IP:3080

For example:
http://192.168.1.50:3080

The official GNS3 documentation recommends using Chrome or Firefox with the Web UI. It also notes that some console applications may require the GNS3 WebClient pack on the client computer.


## Verification Checklist

* [ ] System updated successfully
* [ ] Required dependencies installed
* [ ] GNS3 installed successfully
* [ ] GNS3 version verified
* [ ] GNS3 server starts successfully
* [ ] GNS3 interface is accessible

## Conclusion

You have successfully installed and verified GNS3 on Ubuntu.
