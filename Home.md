#Mining Sensors Project Wiki#

##Overview##
**What is the Mining Sensors Project?**

The Mining Sensors Project is an initiative to develop Wireless Sensor Networks (WSNs) for assessing the Water Quality and Heavy Metal Content of river water in mountainous far-flung areas where small-scale mining activities take place. In addition to being a solid platform for monitoring river quality for scientific and environmental purposes, it also aims to be an early-warning system for residents in such areas who interact with the river on a daily basis.

**Who are involved in this project?**

The project is a joint effort between different departments in several universities across Metro Manila.

1. University of the Philippines' Chemistry Department
1. Ateneo de Manila University's Environmental Science, Chemistry, DISCS, and ECCE Department
1. University of Sto. Thomas' ECE Department

##Installation##
#### I. Android
- **Requirements**
    - An Android Mobile Phone running Android v11 (HoneyComb) to v18 (JellyBean)
- **Instructions**
    1. Download the [latest *.APK file](https://github.com/Francis-T/oread-v1/tree/master/APKs) to the mobile phone.
    1. Using the mobile phone's file manager interface, locate the APK file and install it. Congratulations, you now have the latest working version of OreadV1!

#### II. Arduino
- **Requirements**
    - Arduino IDE (pref v1.0.5)
    - An Arduino Mega 2560 board or any equivalent
    - An Arduino Uno board or any equivalent
- **Instructions**
    1. Download the [latest *.INO file](https://github.com/Francis-T/oread-v1/tree/master/Arduino/ino_files).
    1. Open the INO file in the Arduino IDE. There are two different INO files you can choose to load.
        - oread_arduino.ino: Contains source code for the Sensor Array Module; runs on Arduino Mega 2560
        - autosampler_arduino.ino: Contains code code for the Autosampler Module; runs on Arduino Uno
    1. Connect the Arduino board to your computer via USB
    1. Remember to use the correct settings  under "Tools > Board", "Tools > Settings", and "Tools > Programmer" depending on the Arduino board you are using.
    1. Upload the sketch to your Arduino board

##Development##

#### I. Android
- **Requirements**
    - Android SDK9 to SDK18
    - Several Libraries: android-support-v4, apache-mime4j, httpmime, appcompat-v7, android-support-v7-appcompat
    - An Android IDE for a quick and painless build
- **Instructions**
    1. Clone the Android code from [this part](https://github.com/Francis-T/oread-v1/tree/master/OreadV1Android) of the repository on to your computer.
    1. Add the "OreadV1Android" directory as a new project into your IDE
    1. Download the necessary libraries and import them into your new project
    1. Build the code from your IDE of choice

##Configuration##
The system uses configuration files stored on a remote server to determine its operation parameters as well as the sequences of tasks that it must perform.

These files are downloaded each time the app wakes up from its SLEEP state. If the config file could not be downloaded, the app simply defaults to using a locally-stored config file.

The file itself is an XML file is divided into several sections containing lists of components which define the behavior and operating sequence of the system. The different components of the config file are listed below:
* `<module>`
    * Modules define which internal controllers should be available for the device.
    * This affects whether or not some commands are enabled or not.
* `<condition>`
    * Conditions define the specific set of circumstances under which a `<procedure>` should run
* `<procedure>`
    * Procedures define a set of `<task>`s directed towards a specific part of the operation
* `<task>`
    * Tasks are the basic units of system operation. They are basically commands which tell the program's different internal controllers what to do. For example, consider the task

        `<task id="comm.bluetooth.connectByName" params="HC-05"/>`
        
        This task tells the `comm.bluetooth` controller to perform `connectByName` on `HC-05`. When executed, this task should attempt to connect to device "HC-05" via Bluetooth.
* `<data>`
    * Data are configurable parameters which are loaded and used by the program during runtime. Because they are stored in the config file, they allow the behavior of the system to be changed even without physical access to the mobile phone.

**Example**
`

    <?xml version="1.0"?>

    <configuration id="oread-config" version="1.5" creation-date="9430780188001">
        <module-list>
            <module id="main" type="system"></module>
            <module id="bluetooth" type="comm"></module>
            <module id="network" type="comm"></module>
            <module id="fd_control" type="device"></module>
        </module-list>
        <condition-list>
            <condition id="cond_diag"
                       procedure="diagnostics"
                       description="Diagnostic test for control mechanisms">
                getCurrentHour() != 24;
            </condition>
        </condition-list>
        <procedure-list>
            <procedure id="diagnostics">
                <task id="comm.bluetooth.start" params=""/>
                <task id="comm.bluetooth.connectByName" params="HC-05"/>
                <task id="device.fd_control.start" params=""/>

                <!-- Pump in clean water -->
                <task id="device.fd_control.startCleanWaterDispense" params=""/>
                <task id="system.main.wait" params="20000"/>
                <task id="device.fd_control.stopCleanWaterDispense" params=""/>

                <!-- Drain the reservoir -->
                <task id="device.fd_control.openValve" params=""/>
                <task id="system.main.wait" params="20000"/>
                <task id="device.fd_control.closeValve" params=""/>

                <!-- Drain the reservoir -->
                <task id="device.fd_control.openValve" params=""/>
                <task id="system.main.wait" params="20000"/>
                <task id="device.fd_control.closeValve" params=""/>

                <!-- Pump in sample water -->
                <task id="device.fd_control.startPump" params=""/>
                <task id="system.main.wait" params="20000"/>
                <task id="device.fd_control.stopPump" params=""/>

                <!-- Drain the reservoir -->
                <task id="device.fd_control.openValve" params=""/>
                <task id="system.main.wait" params="20000"/>
                <task id="device.fd_control.closeValve" params=""/>

                <task id="device.fd_control.stop" params=""/>
                <task id="comm.bluetooth.stop" params=""/>
            </procedure>
        </procedure=list>
        <data-list>
            <data id="custom_sleep_interval" type="long" value="62000"/>
        </data-list>
    </configuration>
`


##Running the Program##
#### I. Setting up the Hardware
1. Open the Power Module casing.
1. Connect the 50W Solar Panel to the terminal labelled, **Solar Panel**, on the Power Module. The green LED on the Genasun solar charger should start blinking rapidly -- this indicates that power from the solar panel is being used to charge the internal battery. If not, then consider checking if the power connection is broken, or if the solar panel is not receiving enough sunlight.
1. Connect the Power Splitter to terminal labelled, **5A Max Output**, on the Power Module.
1. Connect the Sensor Array Module and the AsHg Autosampler Module to the Power Splitter.
1. Turn on the Power Module by flipping the Red Switch to the right. This should activate both the Sensor Array and AsHg Autosampler.

#### II. Running the Program
1. Remove the mobile phone from its mounting
1. Check if the Bluetooth and Data Connection features are enabled on the mobile phone. If not, enable them.
1. Launch the **OreadV1** app from the main screen.

#### III. Using the Program
1. Main/Read Screen
    - This screen displays system operation logs and sensor readings.
    - Press the 'Start' button at the top of the screen to activate the system.
    - Likewise, the 'Stop' button can be pressed at any time to halt the system.
    - Sensor readings will be displayed on the table interface at the center of the screen.
    - Perform a double-tap on the empty space between the system control buttons and the sensor readings to display the latest system operation logs written by the app. This feature is useful mostly for debugging.
1. Recent Logs Screen
    - This screen displays the latest system operation logs.
    - To get to this screen, simply swipe right from the Main/Read screen.
    - Quickly tap on the screen twice to refresh the logs. This feature is useful mostly for debugging.
1. Guided Calibration Screen
    - This screen shows a simplified user interface for conducting manual calibration.
    - Press on each step on the list one-by-one, starting from the top, and follow the instructions on the dialog boxes that appear. Each step will show up in green once completed.
    - You can stop the guided calibration at any time (though it is not recommended) by switching to a different screen or closing the app.

##FAQs##