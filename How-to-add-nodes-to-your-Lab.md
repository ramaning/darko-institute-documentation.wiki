**Step-by-Step Guide: How to Add a Node to Your Lab in GNS3 Introduction**

In this practical exercise, you will learn how to add a node to your lab in GNS3. A node can represent a router, switch, firewall, server, virtual machine, or other network device that you will use to build and test your network topology.

**Important Notice to Students**

Please be aware that you will be redirected to your respective lab environment to continue this practical exercise.

From your course module, select the appropriate lab and follow the link or instructions provided to access your assigned GNS3 lab. Once you are redirected to your lab, you can continue with the steps below to add a node.

_**Note: Make sure you are working inside your assigned lab. Do not modify another student's lab or topology.**_

**Step 1: Access Your Course Module**
* Log in to the learning platform.
* Navigate to the course you are currently studying.
* Open the relevant course module containing the GNS3 practical exercise.
* Locate the section or activity related to adding a node to a GNS3 lab.
* Click the link provided to access your respective GNS3 lab.

**Step 2: Open Your GNS3 Lab**

After clicking the lab link, you will be redirected to your assigned GNS3 environment.
You should see the GNS3 Web Interface displaying your lab project.
Before making any changes, confirm that:

* You are logged in to the correct account.
* You are inside the correct lab.
* The project belongs to you or has been assigned to you.
* You can see the existing topology, if one has already been created.

Step 3: Locate the Node Selection Area
On the GNS3 interface, locate the node/device selection panel on the upper side of the screen.
This area contains the devices that are available for use in your lab.
Depending on the GNS3 environment, you may see devices such as:

* Routers
* Ethernet switches
* Layer 3 switches
* Firewalls
* Linux servers
* Docker containers
* Virtual machines
* Other network appliances

**Step 4: Select the Device You Want to Add**
* Look through the available devices in the node selection panel.
* Identify the device you have been instructed to add.
* Click and hold the device.
* Drag the device onto the main workspace/canvas.

For example, if your exercise requires you to add a Cisco router, locate the appropriate Cisco router template and drag it into the workspace.
Important: Only use the device specified by your course or lab instructions unless your instructor has given you permission to use another device.

**Step 5: Place the Node on the Workspace**

After dragging the device onto the workspace:
* Move the device to the desired location.
* Release the mouse button.
* The node will now appear on your topology.

You can move the node around the workspace by clicking and dragging it to another location.
For example:
![alt](https://github.com/ramaning/darko-institute-documentation/blob/main/image/image.png?raw=true)
![alt](https://github.com/ramaning/darko-institute-documentation/blob/main/image/Screenshot%202026-08-26%20140337.png?raw=true)
![alt](https://github.com/ramaning/darko-institute-documentation/blob/main/image/Screenshot%202026-08-26%20142813.png?raw=true)

**Step 6: Rename the Node**

It is good practice to give your devices meaningful names.

To rename the node:
* Right-click the newly added node.
* Select the appropriate option for changing/editing the node name.
* Enter the name specified by your lab instructions.
* Save or apply the change.

For example:

Router → R1
Router → R2
Switch → SW1
Server → Server1

Using meaningful names makes your topology easier to understand and troubleshoot.

**Step 7: Add Additional Nodes if Required**

If your practical exercise requires more than one device, repeat the same process.

For example, you may be required to build a simple topology containing:

        [R1]
          |
          |
        [SW1]
       /     \
    [PC1]   [PC2]

To build this topology:
* Add the router.
* Add the switch.
* Add the required PCs or end devices.
* Arrange the devices neatly on the workspace.
* Connect the devices using the appropriate links.

**Step 8: Connect the Nodes**
Once all required nodes have been added, connect them together.
* Select the Add a Link or connection tool in GNS3.
* Click the first device.
* Select the appropriate interface.
* Click the second device.
* Select the appropriate interface.

For example:

R1 GigabitEthernet0/0
          |
          |
SW1 Ethernet0/0

Make sure you select the interfaces specified in your lab instructions.

**Step 9: Start the Node**

After adding and connecting the devices, you may need to start them.
Depending on the GNS3 interface:

* Right-click the node.
* Select Start, or use the start/play button.
* Wait for the node to boot.

The node's status should change from stopped to running.

Important: Some devices may take several seconds or minutes to boot. 
Do not repeatedly start and stop the device while it is booting.

**Step 10: Verify Your Node**
Before continuing with the practical exercise, verify that the node has been added correctly.

Check that:
* The correct device has been added.
* The device has the correct name.
* The node is positioned correctly.
* The correct interfaces are being used.
* The required connections have been created.
* The node starts successfully.
* There are no error messages.
