The following is an excerpt from [http://wiki.universal-devices.com/index.php?title=ISY-994i_Series_INSTEON:ELK_Security_Module](http://wiki.universal-devices.com/index.php?title=ISY-994i_Series_INSTEON:ELK_Security_Module)


## Requirements
    ELK M1 Gold (4) with firmware 4.6.4 or above
    ELK M1 Gold (5) with firmware 5.2.4 or above
    ELK M1XEP with firmware 1.3.28 or above
    Elk M1 user configured with a 4 or 6 digit access code that is allowed to Arm, Disarm and Bypass the alarm.
    Enable non-secure communications.

Configuring an Elk User with an access code to use from the ISY

*     Go to Users
* *         Select the user that you want to use for the ISY connection
* *         Ensure the user has a 4 or 6 digit access code defined
* *         Select the following checkboxes:
* * *             Arm
* * *             Disarm
* * *             Bypass
* *         Make sure the following are not selected:
* * *             Access
* *         Click the [Send To Control] Button
*     Go to Globals
* *         Select the G29-G42 tab
* *         Select all six Serial Port 0 checkboxes
* *         Click [Send to Control] button (you may need to connect first)
*     Select Save (under the main menu bar)

Enabling Non-Secure Communications on the Elk

Launch the Elk RP2 application and do the following

    Enable the non-secure port for M1XEP
        Go to Account Details, click the [M1XEP setup] button