## **Windows Application**
We developed the GUI via Winform application based on the Microsoft .NET Framework 4.7.2. The entire GUI-based application is coded using C#.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/85d3c8eac39bd135902494b6f29ba58bf03e9938/4180%20Images/Picture1.png)

**Figure 8. User Interface of the Winform Application**

We use a multithreading approach to implement our application. Basically, we have two threads. One handles the GUI (data monitoring and visualization) and its user interaction activities (user-friendly buttons, dropdown boxes, graphs, etc.) The other thread is the serial port handler which sets up the serial port, polls, and manipulates the data in parallel in a while loop.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/8a24c1e9e88a3a2db95a1dc18d56540c69287661/4180%20Images/Picture2.png)

**Figure 9. Winform Application Flow Chart**

### CustomBluetooth Communication Protocol
We designed a custom communication protocol over Bluetooth. A header flag and a tailor flag are implemented to differentiate each data packet (a set of measurements). In the case of incomplete packets, we just discard them and move forward. The data type for each measurement is **byte**.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/8a24c1e9e88a3a2db95a1dc18d56540c69287661/4180%20Images/Picture3.png)

**Figure 9. Winform Application Flow Chart**

At last, we implemented try & catch blocks in multiple sensitive places to ensure the program would not crash when expected exceptions occur. Notice that the serial port thread needs to be killed gracefully to avoid problems, including the port being in use even after the program exits, stopping us from reusing the serial port in the same or different program.