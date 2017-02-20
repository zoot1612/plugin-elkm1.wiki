## Manually Install M1 plugin
Download latest version here: -

1. https://github.com/zoot1612/plugin-elkm1/archive/master.zip

2. Unzip to local directory.

3. Upload the following files to Vera using web interface: -
   * D_ElkAlarmPanel1.json
   * D_ElkAlarmPanel1.xml
   * D_ElkAlarmPanel1_UI7.json
   * D_ElkAlarmPartition1.json
   * D_ElkAlarmPartition1.xml
   * D_ElkAlarmPartition1_UI7.json
   * I_ElkAlarmPanel1.xml
   * J_ElkAlarmPanel1.js
   * J_ElkAlarmPanel1_UI7.js
   * L_ElkAlarmPanel1.lua
   * S_ElkAlarmPanel1.xml

4. Restart LUUP engine.

**Note: - If upgrading from version 2.19 some devices are handled differently and old devices may not be compatible. If possible it is suggested that you delete original device and start with default device template.**

## Usage
### Outputs
Outputs are created using Reply With ASCII String Text Descriptions (SD).

### The following is an excerpt from [http://wiki.universal-devices.com/index.php?title=ISY-994i_Series_INSTEON:ELK_Security_Module](http://wiki.universal-devices.com/index.php?title=ISY-994i_Series_INSTEON:ELK_Security_Module)


## Requirements
* ELK M1 Gold 
* ELK M1XEP
* Elk M1 user configured with a 4 or 6 digit access code that is allowed to Arm, Disarm and Bypass the alarm.
* Enable non-secure communications.

## Configuring an Elk User with an access code
* Go to Users
   * Select the user that you want to use for the connection
   * Ensure the user has a 4 or 6 digit access code defined
   * Select the following checkboxes: -
      * Arm
      * Disarm
      * Bypass
   * Make sure the following are not selected: -
      * Access
   * Click the [Send To Control] Button
* Go to Globals
   * Select the G29-G42 tab
   * Select all six Serial Port 0 checkboxes
   * Click [Send to Control] button (you may need to connect first)
* Select Save (under the main menu bar)

## Enabling Non-Secure Communications on the Elk

### Launch the Elk RP2 application and do the following

* Enable the non-secure port for M1XEP
   * Go to Account Details, click the [M1XEP setup] button
![RP Account Page](https://cloud.githubusercontent.com/assets/11592380/23110406/28171100-f75c-11e6-8b9c-bc51a46bb9ee.png)
   
   * In the M1XEP Setup Window perform the following steps:-
![M1XEP Setup Page](https://cloud.githubusercontent.com/assets/11592380/23110510/e433077c-f75c-11e6-8ac8-5a4d2635e2f7.png)
      * choose the TCP/IP Settings tab
      * Select the Enable non-secure port Checkbox
      * If you are using a static IP address for the M1XEP (this is recommended) then verify that the IP settings are still correct
      * Click the [Send] button to update the M1XEP with your changes
      * If you have changed your IP address config, you may need to reboot the M1XEP
--Click the [Reboot] button to reboot the M1XEP
      * Close the M1XEP setup window
* Test the connection to M1XEP via a non-secure socket (This is how the ISY will talk to the Elk, so let's make sure it is working correctly)

   * (1) In Account Details, change the port to the non-secure port (e.g. 2101)
   * (2) Try to connect to the Elk (Connection -> Network)
![RP Account Network](https://cloud.githubusercontent.com/assets/11592380/23110604/934d6658-f75d-11e6-8496-d3797ebd0abe.png)
* If that works, you should see the indicator in the lower left corner of the ElkRP2 window change from Red to Green, and indicated that the M1g is "Connected"
* Now go back to the 'Account Details' in the ElkRP2 software and change the port back to the secure port for Elk RP2 (2601 by default)
   * Go to M1XEP TCP/IP Settings page if you forgot the secure port number

## FAQ
Q. How to trigger something when the alarm is set off?

A. Follow these steps: -

   * Go to Scenes.
   * Add Scene
   * Select a device...
   * Choose a Partition device.
   * This will give you the following selections: -
      * Armed state
         * _DEVICE_NAME_ is Disarmed
         * _DEVICE_NAME_ is Armed
      * Armed detailed state
         * _DEVICE_NAME_ is Disarmed
         * _DEVICE_NAME_ is Armed
         * _DEVICE_NAME_ is armed Stay
         * _DEVICE_NAME_ is armed Stay Instant
         * _DEVICE_NAME_ is armed Night
         * _DEVICE_NAME_ is armed Night Instant
         * _DEVICE_NAME_ is Force armed
         * _DEVICE_NAME_ is Ready
         * _DEVICE_NAME_ is armed Vacation
         * _DEVICE_NAME_ is Not Ready
         * _DEVICE_NAME_ failed to arm
         * _DEVICE_NAME_ is on Entry Delay
         * _DEVICE_NAME_ is on Exit Delay
      * Alarm Active
         * _DEVICE_NAME_: Alarm is active
         * _DEVICE_NAME_: Alarm is not active
      * Chime Enabled
         * _DEVICE_NAME_: Chime is enabled
         * _DEVICE_NAME_: Chime is not enabled
   * Select the status you are interested in and create scene as per normal.

Note: - These items are also available in the notification section of the partition device.