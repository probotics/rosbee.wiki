The rosbee_propeller folder located in the rosbee_embedded folder contains source code for the Parallax Propeller board of the Rosbee.

## Setup

Requirements:
- Windows XP or above
- [Parallax Propeller Tool](https://www.parallax.com/downloads/propeller-tool-software) installed
- Rosbee connected to the computer running Windows by USB

### Steps
- Download a local copy of the Rosbee repository by either making a local clone or downloading it as [.zip file](../archive/master.zip)
- Open `ros_parallax_diff_drive v1.3.spin` located in the `rosbee_embedded/rosbee_propeller` folder with the Parallax Propeller Tool software
- Check if the Propeller Board can be identified (F7):
![Identify Propeller Hardware](./images/propelleridentify.png)
- If found the Propeller Tool reports back with the COM port:
![Propeller Found](./images/propelleridentify_2.png)
- Flash the software to the EEPROM of the Propeller board (F11)
![Flashing to EEPROM](./images/propellerload_eeprom.png)