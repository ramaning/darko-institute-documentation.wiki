****# **# How to Install GNS3 on Ubuntu******

**## ## Overview**

This guide explains how to install and configure GNS3 on Ubuntu 24.04.

### ## Requirements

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

## Step 4: Verify the Installation

Run the following command:
sudo add-apt-repository ppa:gns3/ppa-v3 -y

```bash
gns3server --version
```

The system should display the installed GNS3 version.

## Step 5: Start GNS3

Start the GNS3 server and verify that it is running correctly.

## Step 6: Access the GNS3 Interface

Open the GNS3 client or connect to the GNS3 server using the appropriate IP address and port.

## Troubleshooting

### Problem: GNS3 Server Does Not Start

Check the service status and logs.

```bash
systemctl status gns3
```

### Problem: Permission Denied

Ensure that the user has the required permissions.

## Verification Checklist

* [ ] System updated successfully
* [ ] Required dependencies installed
* [ ] GNS3 installed successfully
* [ ] GNS3 version verified
* [ ] GNS3 server starts successfully
* [ ] GNS3 interface is accessible

## Conclusion

You have successfully installed and verified GNS3 on Ubuntu.
