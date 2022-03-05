# Installation
<img src="https://www.tritech.co.uk/media/products/9e9dd76fd4f547150d948ba49b7f92b3_74108.jpeg" width="100"/>

Für den BlueROV wird das Sonar der Firma Tritech verwendet. Die Kommunikation findet über das RS232-Protokoll mit dem Raspberry Pi statt
und wird im Anschluss über USBIP an den Topside-Computer übermittelt.

## Anschluss

<img src="https://github.com/Vincent1334/BlueROV2-ROS/blob/main/img/Pin-out%20Diagram.png" width="600"/><img src="https://kompendium.infotip.de/files/wdb/GRAFIK/2400_SCHNITTSTELLEN/2490_RS232/ABB_2490_01_08_Null_s.gif" width="500"/>

Für die Kommunikation müssen die Anschlüsse TX, RX und Ground entsprechend an einen DB9-Stecker angelötet werden. Da wir das Sonar direkt mit dem Computer kommunizieren lassen, ist darauf zu achten eine Nullmodemverbindung zu wählen (RX und TX werden einfach vertauscht).

DC+ und DC- müssen an eine geeignete Versorgungsquelle angeschlossen werden (12 - 48 Volt). Für genauere Informationen zu dem Sonar gibt es das [User manual](https://www.tritech.co.uk/media/products/small-rov-mechanical-sector-scanning-sonar-tritech-micron_hardware_manual.pdf?id=da747609).

## Montage

Für die Montage auf dem BlueROV kann problemlos die [Montageplatte](https://cad.bluerobotics.com/PING360-M-FRAME-MOUNT-R1-PUBLIC.zip) des Ping360 Sonars von BlueRobotic verwendet werden.

## Software

Zum Testen kann die Genesis Software (Windows) verwendet werden.
Für Linux gibt es das ROS Package https://github.com/mcgill-robotics/ros-tritech-micron (Kinetic)
oder das ROS Package https://github.com/RobDos/Tritech-Micron-Driver (Noetic)

## Problembehandlung

Das Script [getUsbPort](https://github.com/Vincent1334/BlueROV2-ROS/blob/main/getUsbPort.bash) kann euch dabei helfen, den richtigen Port des RS232-Adapters zu finden.

Überprüfen Sie die Standart Baudrate (115200).

Wenn dem ROS-Node der Zugriff auf den Port verweigert wird, kann folgender Befehl helfen.
```
sudo chmod 0777 /dev/ttyUSB0
```




