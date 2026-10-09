# Install Arduino IDE

The Arduino Integrated Development Environment - or Arduino Software (IDE) - contains a text editor for writing code, a message area, a text console, a toolbar with buttons for common functions, and a series of menus. It connects to different boards’ hardware to upload programs and communicate with them.

You can find the installation instructions in their official docummentation here: [**Download and install Arduino IDE**
](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE)

After installing the Arduino IDE, you will see the next window.

<img width=85% alt="Arduino IDE" src="https://github.com/user-attachments/assets/6d6e3696-132f-43db-904c-ee6bd8f080ab" />

## Install Electronic Cats Boards using Arduino Boards Manager 

After you have the Arduino IDE, you will have to install our boards package. 

1. In Arduino IDE, go to: `File > Preferences`.

<img width=85% alt="Arduino IDE preferences" src="https://github.com/user-attachments/assets/790a7135-afbc-4033-a313-6259cc34a80e" />

2. Add the following URL to the 'Additional Boards Manager URLs' input field:

```
https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json
```

<img width=85% alt="Additional Boards Manager URLs" src="https://github.com/user-attachments/assets/b2e492af-9408-41f4-836d-63ee35e1c672" />


3. Save the changes by pressing the "OK" button.
4. Open the "Boards Manager" by going to: `Tools > Board > Boards Manager`.
5. Search _**Electronic Cats Mbed OS RP2040 Boards**_.
6. Look for the board package by Electronic Cats and click on INSTALL to start the installation.

<img width=85% alt="Board manager" src="https://github.com/user-attachments/assets/12002e2f-225e-463c-a667-6ac9e43ac2f9" />

7. Once installed, you can select the BomberCat from the `Tools > Boards` menu.

<img width=85% alt="BomberCat selection" src="https://github.com/user-attachments/assets/5f6aa2f7-bc31-43e5-a947-5abae254af18" />

## Install the PN7150 Library

PN7150 library is a driver for the NFC controller used in the BomberCat, so installing this library is crucial.

1. In Arduino IDE go to: `Sketch > Include Library > Manage Libraries`.
2. Type **_PN7150_** in the search bar
3. Click on "INSTALL" on the library developed by Electronic Cats and wait for the installation to be completed.

<img width=85% alt="image" src="https://github.com/user-attachments/assets/97af5c02-d782-4df0-8882-da76b1182006" />

# Examples

Below are all the functions that can be performed with the BomberCat using the programs that we have developed and that you can find in the firmware's repository by clicking [here](https://github.com/ElectronicCats/bombercat-firmware).

## Detect Tags

Example to read, write and emulate NFC cards.

It works together with the [PN7150.h](https://github.com/ElectronicCats/BomberCat/wiki/4.-First-Steps-with-Arduino#install-the-pn7150-library) library, which helps create a global NFC device interface object.

The BomberCat displays the cards it has in range as well as identifies its protocol and technology.

The BomberCat has two modes:

* **Mode 1**: Where the BomberCat reads the information from the NFC card, this mode also allows you to write information to the NFC cards. It can detect multiple NFC cards if they have the same protocol.

<p align="center">
	<img src="https://user-images.githubusercontent.com/107638696/202246891-eab575ef-a7a5-4e37-ab03-3982d3b73271.gif" width=600>
</p>

> _[Full YouTube video example - BomberCat Detect Tags](https://www.youtube.com/watch?v=2OUWNkKN-Vg&t)_

* **Mode 2**: BomberCat will emulate the NFC card, allowing you to use it as if it were the real one.

This 2nd mode is only accessible using the Wifi Web Server example.

After each reading, the configuration mode is restarted.

The NFC standards offer support for many protocols, and various types of cards can be emulated.
> [!IMPORTANT]
> To know the protocols supported by this board, please click here [BomberCat/wiki/2.-BomberCat/tech-specs](https://github.com/ElectronicCats/BomberCat/wiki/2.-BomberCat#tech-specs)

## ESP32 Serial Passthrough Flash

NINA and ESP32
Using an Arduino MCU, serial pass-through for flashing.

This Arduino sketch [enables you to flash](https://www.xecor.com/blog/flash-programming-basics-tools-applications) an ESP32 (through an RP2040 or comparable MCU), watch bootloader messages, and send AT commands.

Voltage level shifters must be used on the connections to ESP if the MCU is not running at 3.3V.

Though only ESP32 has been tested, the application may possibly operate on other ESPs.

Constructed and examined using an Arduino RP2040-based.

There are no guarantees that the software will run on MCUs lacking native USB.

The Visual Micro serial monitor, the Arduino serial monitor, and [PuTTY](https://putty.org/index.html) in serial mode have all been used to test sending AT commands.

The same holds true for bootloader output monitoring.

ESP32's official Flash Download Tool was used to upgrade or flash the firmware.

## MagSpoof MQTT

For this example is going to be used an [MQTT Broker](https://www.emqx.com/en/blog/the-ultimate-guide-to-mqtt-broker-comparison), which serves as a centralized hub that manages and routes messages between connected clients. It operates using the publish/subscribe messaging pattern.

By simulating the electromagnetic pulses used by magnetic stripes cards, MagSpoof mode effectively simulates these cards.

It connects to a Wi-Fi network (WPA/WPA2), and creates a random client ID, then posts an announcement ("hello I'm here") on ["test.mosquitto.org"](https://test.mosquitto.org/) through port 1883. It can also be connected to an open or WEP network.

With an MQTT broker, you can check to see if it is functioning properly by entering the IP address of the BomberCart, which is shown on the serial monitor, and the port, from which you can view the message transmitted in the broker.

Given this example uses an MQTT Broker, it gives us the possibility to send the tracks to one BomberCat from any place. This is how it works:

1. BomberCat is energized (by using a battery or plugging it into a computer (i.e. Computer 1), with the Serial Monitor opened).
2. Another computer (i.e. Computer 2) in a different place runs an MQTT broker. Computer 2 will send a message to the broker under a specific Topic.
3. BomberCat connected to the MQTT broker and subscribed to the same Topic receives a payload containing the information of the tracks.
4. BomberCat emulates the tracks.
3. A card reader will receive the tracks emulated by the BomberCat's MagSpoof coil.

The animations below show the process. Notice that, any message can be sent to the broker and the BomberCat will send the same data to the coil to be emulated as it was tracks.

<p align="center">
	<img src="https://github.com/user-attachments/assets/1cafe7e3-70a3-4d9e-bb42-9dd6d27fedeb" width=800>
</p>

<p align="center">
	<img src="https://github.com/user-attachments/assets/f6d2e502-c39b-4ca5-b22b-a7dd9f965928" width=800>
</p>

There is one restriction: any message will be emulated as long as the same one contains all the sentinels to differentiate the start and the end of both, Track 1 and Track 2. If the message does not satisfy the specifications, BomberCat will not emulate the tracks.

<p align="center">
	<img src="https://github.com/user-attachments/assets/8b0a0073-abaa-4996-8b49-f9b5c78db64e" width=800>
</p>

<p align="center">
	<img src="https://github.com/user-attachments/assets/b3a0b984-b7f6-4087-9392-aaa6b2c9f28e" width=800>
</p>

## MagSpoof CSV Attack.

This example included in the library allows the user to do a [CSV attack](https://medium.com/@Land2Cyber/csv-injection-a-hunters-guide-to-exploiting-spreadsheet-vulnerabilities-78e15eb10741) via MagSpoof, CSV injection occurs when malicious code is inserted into a CSV file, which can then be executed by vulnerable applications when the file is opened, to do it perform the following:
1. Upload the MagSpoof CSV attack example.
2. The BomberCat enters its mode USBMassStorage mode.
3. Drag and drop the file `dava.csv` into the BomberCat.
4. Upload the code again.
5. The CSV attack will begin.

BomberCat will send all the card's data from CSV via MagSpoof.

## WiFiWebSever

> [!IMPORTANT]
> To use this example, you must download and install the libraries required for this example. The needed libraries are:
> - [Preferences, Electronic Cats fork](https://github.com/ElectronicCats/Preferences). To correctly download this library, please clone the repository and do not download from the releases section. Then add it as a .zip in Arduino IDE.
> - [ezButton](https://github.com/ArduinoGetStarted/button)
> - [WiFiNINA](https://github.com/arduino-libraries/WiFiNINA)
>
> To learn more about the usage, please visit: [BomberCat/firmware/WiFiWebServer](https://github.com/ElectronicCats/bombercat-firmware/tree/main/WiFiWebServer)

Use the WiFi module of the BomberCat to create a web server that can be accessed by any device connected to the same network.

Features in this example:
* MagSpoof (spoof/emulate any magnetic stripe or credit card)
* Read NFC tags
* Emulate NFC ID
* Configure the BomberCat's WiFi network name and password.

### Setup
1. Connect your BomberCat to your computer using the USB-C cable or use a battery to turn it on.
2. Wait for the board to create the WiFi network. You should see something like this:

<p align="center">
	<img src="https://raw.githubusercontent.com/ElectronicCats/BomberCat/main/firmware/WiFiWebServer/sources/Screenshot_1.png" width=250/>
</p>

3. Connect your device to the BomberCat WiFi network using the password `password`. You can change the WiFi network name and password in the `Device Config` tab of the web interface.

<p align="center">
	<img src="https://raw.githubusercontent.com/ElectronicCats/BomberCat/main/firmware/WiFiWebServer/sources/Screenshot_2.png" width=250/>
</p>

4. Open a web browser and go to http://192.168.4.1. You should see the web page served by the BomberCat.

<p align="center">
	<img src="https://raw.githubusercontent.com/ElectronicCats/BomberCat/main/firmware/WiFiWebServer/sources/Screenshot_3.png" width=250/>
</p>

## Client Relay NFC and Host Relay NFC.

**2 or more BomberCats are needed to perform the relay attack.**

A relay attack involves an attacker intercepting communication between two parties and relaying it to another device without examining or altering it.

With the help of this example, a BomberCat will read the desired card and transmit the information to a second BomberCat located somewhere else. The information is sent to a payment terminal or something like that by the BomberCat that receives it.

For more information watch the YouTube video [BomberCat - NFC Card relay attack](https://www.youtube.com/watch?v=BEemmRbQAz8&ab_channel=ElectronicCats)

### Coordinator python script

This script receives requests from BomberCat clients that want 
to connect to a given BomberCat host, it also takes care of releasing 
the status of the host once the connection is terminated.

Example: use the following python script to connect to the broker named "test.mosquitto.org"

1. Open a terminal window.
2. Go to the directory where the script is.
3. Run the command `pip install paho-mqtt==1.6.1` to install the specific version of [paho-mqtt](https://pypi.org/project/paho-mqtt/) that works with the script.
4. Run the command `python cordinator.py test.mosquitto.org`
   
<p align="center">
<img src="https://github.com/user-attachments/assets/9b033a4f-eccf-4896-9c79-fe02115e7819" width=750 />
</p>

> [!NOTE]
> The coordinator script must be running before powering up both clients and hosts.

### Host Relay NFC

To be able to enter the tracks of the magnetic band of a card, it is necessary to modify the [Arduino-SerialCommand library by @kroimon](https://github.com/kroimon/Arduino-SerialCommand).

Change in SerialCommand.h
```C
// Size of the input buffer in bytes (maximum length of one command plus arguments)
#define SERIALCOMMAND_BUFFER 32
```
to
```C
// Size of the input buffer in bytes (maximum length of one command plus arguments)
#define SERIALCOMMAND_BUFFER 255
```
Change in SerialCommand.cpp
```C
strcpy(delim, " "); // strtok_r needs a null-terminated string
```
to
```C
strcpy(delim, "-"); // strtok_r needs a null-terminated strin
```

#### Commands.

The following commands are available to use in the `Host_Relay_NCF.ino` program:
* _**set_n**_: Assigns an identifier number to hosts.
* _**setup_wifi**_: Configures the WiFi settings, including the SSID and password.
* _**setup_mqtt**_: Configures the MQTT server settings, including the server address.
* _**setup_track**_: Allows the user to set the track data that the BomberCat will send over MQTT.
* _**get_config**_: Displays the current WiFi, MQTT, Tracks, Host and ID settings.
* _**help**_: Shows a list of available commands.

To use these commands connect the BomberCat and set the baud rate to 9600 in your serial terminal program. The user can send them using the format command-<arg0>-<arg1>-...-<argn> and press Enter key. 
    
#### Examples

To set the number of the host, the user can send the command set_n followed by the desired number.

<p align="center">
<img src="https://github.com/user-attachments/assets/1aa7d69f-ca10-4289-9ab0-814554323e67" width=750/>
</p>

To set the WiFi settings, the user can send the command setup_wifi followed by the desired SSID and password.

<p align="center">
<img src="https://github.com/user-attachments/assets/2048a7b7-6f19-4f7c-9247-e67e495ddaef" width=750/> 
</p>
	  
To set the MQTT settings, the user can send the command setup_mqtt followed by the desired MQTT Broker.

<p align="center">
<img src="https://github.com/user-attachments/assets/a4caaa82-949d-444f-a42e-06e00e7f18b6" width=750/>
</p>

To set the tracks, the user can send the command setup_track followed by the tracks.

<p align="center">
<img src="https://github.com/user-attachments/assets/e202eb44-d1c0-491a-8240-8562549601e8" width=750/>
</p>

> [!IMPORTANT]
> The tracks must be sent in the same line, without any space between them, looking like: %B123456781234567^LASTNAME/FIRST^YYMMSSSDDDDDDDDDDDDDDDDDDDDDDDDD?;123456781234567=112220100000000000000?

To see the current configuration, the user can send the command get_config.

<p align="center">
<img src="https://github.com/user-attachments/assets/69e1eb3c-c731-493e-a794-ec5e495876c1" width=750/>
</p>

To look for the commands available, the user can send the command help.

<p align="center">
<img src="https://github.com/user-attachments/assets/7cee3f42-09c6-4552-b853-4e3608c73c32" width=750/>
</p>
   
If an error occurs, the response to the command will be ERROR.    

### Client Relay NFC

#### Commands.

Here is a description of the commands that can be used with the Client_Relay_NFC.ino program:
* _**set_h**_: Sets the host number with which we want to establish the connection.
* _**set_n**_: Assigns an identifier number to clients.
* _**setup_wifi**_: Configures the WiFi settings, including the SSID and password.
* _**setup_mqtt**_: Configures the MQTT server settings, including the server address.
* _**mode_nfc**_: Enables the NFC mode, allowing it to read NFC cards.
* _**mode_ms**_: Enables the magnetic spoof mode, allowing it to mimic the signals of a magnetic strip card.
* _**free_h**_: Frees the current host number, allowing it to be used by another device.
* _**get_config**_: Shows the current configuration, including the WiFi SSID, password, and MQTT server address.
* _**help**_: Shows a list of available commands.
    
#### Examples

To set the client number with which it will be identified, the user can send the command set_n.

<p align="center">
<img src="https://github.com/user-attachments/assets/74f5a7d7-ee11-4192-a2f3-21395eae9fa7" width=750 />
</p>

To configure the WiFi settings, including the SSID and password, the user can send the command setup_wifi.

<p align="center">
<img src="https://github.com/user-attachments/assets/fac22834-a8b4-4815-aa4a-033110ac2690" width=750/>
</p>

To configure the MQTT server settings, including the server address, the user can send the command setup_mqtt.

<p align="center">
<img src="https://github.com/user-attachments/assets/9b4aae2d-e654-41ae-8226-9782d6d5b896" width=750/>
</p>

To enable the NFC mode, the user can send the command mode_nfc.

<p align="center">
<img src="https://github.com/user-attachments/assets/0ab18883-fdba-4ad4-8f22-b12d5440e7d7" width=750/>
</p>

To enable the MagSpoof mode, the user can send the command mode_ms.

<p align="center">
<img src="https://github.com/user-attachments/assets/afb1c57d-4fef-4709-b196-8d861548e575" width=750/>
</p>

To show the current configuration, including the WiFi SSID, password, and MQTT server address, the user can send the command get_config.

<p align="center">
<img src="https://github.com/user-attachments/assets/3091e7dd-5d88-4095-8a85-2875fbca0fb0" width=750/>
</p>

To show a list of the available commands, the user can send the command help.

<p align="center">
<img src="https://github.com/user-attachments/assets/36ed0cf5-d05a-419d-9b19-fe395764b498" width=750/>
</p>

To set the host number with which we want to establish the connection, the user can send the command set_h.

<p align="center">
<img src="https://github.com/user-attachments/assets/a6fa08fd-fbcb-46b7-97aa-23392093fc9b" width=750/>
</p>

To free the current host number, the user can send the command free_h.

<p align="center">
<img src="https://github.com/user-attachments/assets/bbf381c0-9584-4556-9ac2-61699b52a3dd" width=750/>
</p>


To use the BomberCat in MagSpoof mode with the magnetic band stored on host 8 the following sequence of commands would be used:

    command: mode_ms
    response: OK
    command: set_h-08
    response: OK
    response: OK
    
To use the BomberCat in NFC mode a card must be inserted in host 8 and the following sequence of commands would be used:

    command: mode_nfc
    response: OK
    command: set_h-08
    response: OK
    response: OK  
    
When using a BomberCat client to request the exchange of data with an NFC card on a host, a time of 10 seconds will be counted, after which the requested host will be released.    

## MagSpoof

Any magnetic stripe or credit card may be faked or emulated using MagSpoof.

It can work "wirelessly", even with conventional magnetic stripe and credit card readers, by producing a powerful electromagnetic field that mimics a conventional magnetic stripe card. 

Allows you to store all of your credit cards and magstripes in one device.

Works on traditional magstripe readers wirelessly.

Supports all three magnetic stripe tracks, and even supports Track 1+2 simultaneously.

1. Put the board into its Bootloader mode.
2. In the files manager window that opened, copy the file TEST_BOMBERCA2T.UF2
3. Open the Arduino Serial monitor and a notepad.
4. Insert the MagSpoof coil into the card reader.
5. Hold down the Button 1 for a second.

<p align="center">
	<img src="https://user-images.githubusercontent.com/107638696/202248460-a83186ac-647e-4b05-9f09-fb9ab79978d5.gif" width=600>
</p>

> _[Full YouTube video example - BomberCat MagSpoof](https://www.youtube.com/watch?v=YKPMOYWtX9k&t)_