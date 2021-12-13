## **Windows Application**
We developed the GUI via Winform application based on the Microsoft .NET Framework 4.7.2. The entire GUI-based application is coded using C#.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/85d3c8eac39bd135902494b6f29ba58bf03e9938/4180%20Images/Picture1.png)

**Figure 8. User Interface of the Winform Application**

We use a multithreading approach to implement our application. Basically, we have two threads. One handles the GUI (data monitoring and visualization) and its user interaction activities (user-friendly buttons, dropdown boxes, graphs, etc.) The other thread is the serial port handler which sets up the serial port, polls, and manipulates the data in parallel in a while loop.

