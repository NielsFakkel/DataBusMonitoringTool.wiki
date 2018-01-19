# Installation
1.	Make sure to install [Mingw32bit](http://mingw.org/wiki/Getting_Started) first and add the bin library to your system Environment variables.
2.	Download the code from [github](https://github.com/NielsFakkel/DataBusMonitoringTool)
3.	Unzip the folder and go to Application->release
4.	Execute the    databusmonitor Application
Note: For further development, install [QT](https://www.qt.io/download) and open the monitoringtool.pro file in the Development folder of the Github.
# Usage
Before using the Data Bus Monitoring Tool, first open the settings window, hitting the  Configure button or do Alt+C. Here the Serial COM port has to be selected to connect to the Data Bus. Also the Baud rate can be changed equal to the one of the Data Bus, note for an exact number choose the custom option and type it in. On the bottom of this window the Hexadecimal mode can be selected, if checked this will show all next messages in Hexadecimal numbers instead of ASCII characters. Do not forget to click apply before continuing.

To start the Monitoring hit the  Connect button or do Ctrl+O, this will open the Serial connection and start the capturing of the stream. It will show the stream bytes left, the captured messages top right and the message information bottom right.
To stop the Monitoring hit the  Disconnect button or do Ctrl+D, this will break the connection to the serial port and stop the stream. However there might be still data in the buffer.
To clear the buffer and terminal window hit the  Clear button or do Alt+C.
To save a log file of all messages, hit the  Save button or do Ctrl+S, this will open an explorer window in which a storage location and name can be given. The log file can be opened using a regular notepad and includes information about each message and its: date, time, address and size.


