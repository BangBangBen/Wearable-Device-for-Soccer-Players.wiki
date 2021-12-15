# Overview

Wireless wearable biosensor systems have the potential to provide continuous measurements of useful biosignals of soccer players. However, there has been limited research on non-invasive biosensors for real-time monitoring of players’ physical health while measuring performance abilities. Currently, there are cardiac monitoring wearable devices and soccer devices centered around distance and acceleration parameters on the market. There are no devices currently centered around measuring a soccer player’s physical and mental state during a vigorous workout. We want to build a flexible and fully integrated wireless wearable biosensor system that can measure the biosignals including electromyography, PPG, changes in perspiration (conductance of the skin), sweat metabolites (glucose and lactate), skin temperature, and electrolytes in sweat, as well as the 3-axis acceleration and angular velocity of the players' dominant foot to determine the overall state of players as the game progresses. I think this counts as "Develop a new embedded device that uses mbed".


![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture5.png)

**Figure 1. High-level system block diagram of the wearable biosensor device showing the signal transduction (orange), processing (green), energy management (red), wireless transmission (blue) paths from sensors to the mobile user interface (gray).**


# Pin Wiring
|Mbed|IMU|Bluetooth|GSR|PPG|Thermistor|Power|
|---------|---------|---------|---------|---------|---------|---------|
|Vin|VDD|VCC|Vin|Vin|Vin|+|
|GND|GND|GND|GND|GND|GND|GND|
|p9||RXD|||||
|p10||TXD|||||
|p15||||Signal|||
|p17|||gsr||||
|p18|||sig||||
|p19|||||Signal||
|p27|SCL||||||
|p28|SDA||||||




# Galvanic Skin Response
Considering the galvanic skin response sensor (GSR), it is primarily used to measure the electrodermal activity of the skin, where sweat and other psychological factors can directly alter the electrical characteristics on the surface of the skin. Two components of GSR are measured with our configuration, being both tonic and phasic [16]. Tonic is the slower time-varying GSR signal that varies from tens of seconds to possibly several minutes, which is typically called the skin conductance level [17]. The baseline of this signal is highly dependent upon the individual being measured and is generally related to autonomic reasons. This would include their general level of stress, fitness level, sweat gland activity, and other factors at the time of measurement. The phasic component is appropriately referred to as a response, a highly rapid event-based fluctuation that represents the instantaneous change in skin conductance from second to second. Being event-based, the response of this signal varies heavily based on the external environment and fluctuating biological changes, which could include visual stimuli and mental state, among others. A typical GSR signal is demonstrated in Figure 2, where the subject is at rest.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture6.png)
![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture7.png)
![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture8.png)

**Figure 2. GSR testing configuration with corresponding measurements of an individual at rest.**

As expected, when measuring over a constant time interval of two minutes, the tonic component indicates a gradual change in the skin conductance level over this period of time. By contrast, the phasic component is shown to oscillate for the duration of the measurement. To minimize the high-frequency noise of the electronics (typically 50-60 Hz), the pre-packaged GSR sensor implements a low-pass filter. Furthermore, a moving-median filter is applied in order to mitigate the artifacts produced by rapidly moving electrodes [17]. Maintaining flush contact with the skin and minimizing electrode movement were also crucial for limiting these artifacts to retain usable and continuous data throughout the course of a typical soccer game.

```C++
// calculate baseline to compare against
void Get_Baseline(void)
{
    double sum = 0;
    wait(1);
    for(int i=0; i<500; i++) {
        gsrValue  = sig;
        sum += gsrValue ;
        wait(0.005);
    }
    baseline = sum/500;
    //printf("baseline = %f\n\r", baseline);
}
 
// main loop, compare against baseline
// sound buzzer if a >5% change happens
void hum_R(void const *arg)
{
    float delta;
    float Serial_Port_Reading;
    int hr;
    Get_Baseline();
   
    while(1) {
        gsrValue  = gsr;
        phasic = sig;
        delta = gsrValue  - phasic;
        if(abs(delta) > 0.05) {
            gsrValue = gsr;
            delta = baseline - gsrValue;
        }
        hr = 254* (phasic);
        //pc.printf("HR!!: %f\n", phasic);
        //Human_Resistance = ((1024+2*Serial_Port_Reading)*10000)/(512-Serial_Port_Reading);
        Human_Resistance = hr;
        Thread::wait(100);
    }
}
```

# Skin Temperature
With temperature readings being of interest in relation to health issues or injuries, such as heat exhaustion, an NTC thermistor was embedded within the Nylon band in order to continuously measure temperature from the user. For the case of an NTC thermistor, the temperature and corresponding resistance have an inverse relationship. In order to indirectly measure the resistance of the thermistor, a voltage divider circuit with a proof resistor was used with the microcontroller (Figure 3). 

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture9.png)
![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture10.png)

**Figure 3. Thermistor testing configuration with corresponding measurements of an individual.**

From this resistance, the Steinhart-Hart method was utilized [18]. This method involves determining coefficients that are fitted to an approximate solution curve, dependent upon operating points of the specific thermistor (determined from empirical measurement or datasheet). After determining these coefficients, a resistance value is measured, from which the corresponding temperature can be calculated. The results in Figure 3 demonstrate this measurement, where the baseline temperature at the beginning of the measurement represents the ambient temperature of the room. A rapid increase and decrease in the temperature readings follow from introducing and removing the thermistor from contact with the skin.

```C++
void skin_temp(void const *arg) {
    float R1 = 4700*1.4773; //thermistor resistance at 15C
    float R2 = 4700; //thermistor resistance at 25C
    float R3 = 4700*0.69105; //thermistor resistance at 35C

    float T1 = 288.15; //15C
    float T2 = 298.15; //25C
    float T3 = 308.15; //35C

    float L1 = log(R1);
    float L2 = log(R2);
    float L3 = log(R3);
    float Y1 = 1/T1;
    float Y2 = 1/T2;
    float Y3 = 1/T3;

    float g2 = (Y2-Y1)/(L2-L1);
    float g3 = (Y3-Y1)/(L3-L1);

    float C = (g3-g2)/(L3-L2)*(1/(L1+L2+L3));
    float B = g2 - C*(L1*L1 + L1*L2 + L2*L2);
    float A = Y1 - L1*(B + L1*L1*C);
    
    float Vt;
    while(1) {
        Vt = skinTemp;
        //float R = 9900*(1/Vt - 1); //9900 is the resistance of R1 in voltage divider
        float R = 4900 * Vt / (1 - Vt);

        float T = 1/(A + B*log(R) + C*log(R)*log(R)*log(R));
        //pc.printf("Vt: %f\n\r", Vt);
        //pc.printf("R: %f\n\r", R);
        
        temp_skin=(uint8_t)(T-273.15); 
        //pc.printf("temp: %d\n", temp_skin);
        //pc.printf("Skin temp: %f C\n\r", T-273.15);
        Thread::wait(100);      
    }
    
}
```

# Step Counter
The pedometer is designed to detect vertical movement at the thigh. It is used to measure the number of steps and provide an estimate of the distance walked/run. Methods for detecting steps and analyzing them have attracted significant interest because of their many applications [19]. This project explores methods to accurately detect soccer players' steps when they are on the field. Studies have shown that there is a positive correlation between short-passing abilities and agility [20]. A game or practice full of short passes tends to be quicker-paced and would mean that there would be a higher overall step count which is why a step count tracking method was proposed. A step count algorithm is said to analyze the three-axis acceleration data from the Inertial Measurement Unit (IMU). 
Considering that one axis will have relatively larger periodic acceleration changes, no matter how the player wears the pedometer, peak detection and a dynamic threshold-decision algorithm for acceleration on all three axes are essential for detecting a unit walking or running cycle [21]. This is at the core of understanding how to design a method to detect soccer players' steps.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture11.png)
![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture12.png)

**Figure 4. a) IMU, and b) typical patterns of accelerations on x-, y-, and z-axis measured on a moving individual.**

Hence the step count algorithm consists of four main parts. First and foremost,  the mean value of a sliding-window spatial filter is introduced to smooth the result. In this way, the data gained from the IMU could be smoother, so the result would be more accurate. Then a dynamic threshold is defined to detect the step; the algorithm dynamically updates the max and min value on three axes to find out which axis is the current active axis. After finding out that the algorithm sometimes seems too sensitive, we further employed the precision control mechanism to filter the abnormal points and cancel the high-frequency noise. It consisted of a  linear feedback shift register and a dynamically changing value we fine-tuned. So that if the new datapoint's value is higher than the original one plus the delta, the new datapoint should replace the old one.  In the end - the Step Detection part, an algorithm to filter out some unnecessary error steps is employed. In this project, we set the continuous movement for at least five steps before it is considered as walking/running.  The samples on the most active axis were chosen for every 200 ms.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture4.jpg)

**Figure 5. Flowchart of pedometer subroutine**
```C++
//Functions are in the external library and files
void step_counter(void const *arg) {
    
    peak_value_init(&acc_peak);
    struct acce ac2;

    while (1)
    {
        timer.reset();
        timer.start();
        uint16_t i = 0;
        float temp = 0;

        for (i = 0; i < FILTER_CNT; i++)
        {
            while(!IMU.accelAvailable());
            //pc.printf("11\n");
            IMU.readAccel();
            ac2.x = IMU.calcAccel(IMU.ax);
            ac2.y = IMU.calcAccel(IMU.ay);
            ac2.z = IMU.calcAccel(IMU.az);
            
            temp = ac2.x * DATA_FACTOR;
            acc_data.info[i].x = (short)(temp);

            temp = ac2.y * DATA_FACTOR;
            acc_data.info[i].y = (short)temp;

            temp = ac2.z * DATA_FACTOR;
            acc_data.info[i].z = (short)temp;
            
            Thread::wait(5);
        }

        filter_calculate(&acc_data, &acc_sample);

        peak_update(&acc_peak, &acc_sample);

        slid_update(&acc_slid, &acc_sample);

        detect_step(&acc_peak, &acc_slid, &acc_sample);
        
        timer.stop();
        if(timer.read_ms() <= 20)
            Thread::wait(20 - timer.read_ms());
        //Thread::wait(5);
        
    }
    
}
```

The algorithm above works well on the data collected by the smartphone, however, it does not work stably on the Mbed with the data from the IMU. There is a simpler but effective algorithm. Obtain the magnitude of the acceleration by formula sqrt(x^2+y^2+z^2). Manually analyze the large datasets to get a threshold, which is 1.5 for the prototype. Moreover, there is a timer to eliminate the high-frequency noise, which is 300 ms for the prototype. When meeting both conditions, the step count increases.
```C++
void step_counter(void const *arg) {
    
    struct acce ac2;
    float mag;
    timer.start();
    
    while(1) {
        while(!IMU.accelAvailable());
        //pc.printf("11\n");
        IMU.readAccel();
        ac2.x = IMU.calcAccel(IMU.ax);
        ac2.y = IMU.calcAccel(IMU.ay);
        ac2.z = IMU.calcAccel(IMU.az);
        mag = sqrt(pow(ac2.x, 2) + pow(ac2.y, 2) + pow(ac2.z, 2));
        
        if (mag > threshold && timer.read_ms() > 300) {
            //pc.printf("%d \n\r", timer.read_ms());
            step += 1;
            timer.stop();
            timer.reset();
            timer.start();
        }
        Thread::wait(5);
    }
}
```


# Photoplethysmography
The heart of a soccer player endures extreme physical stress over and over during each extreme fierce game, the temporary damage may lead to remodeling of the heart or physical changes such as thicker heart walls and scarring of the heart. High-intensity exercise can acutely increase the risk for sudden cardiac arrest or sudden cardiac death in individuals with underlying cardiac disease. Therefore, a PPG sensor is embedded in our device to determine the heart rate of the user. 
Photoplethysmography (PPG) is a simple and low-cost optical technique that can be used to detect blood volume changes in the microvascular bed of tissue. The PPG waveform comprises a pulsatile physiological waveform attributed to cardiac synchronous changes in the blood volume with each heartbeat [22]. The PPG circuit is designed including a trans-impedance amplifier (TIA) to convert the current that the photodiode produced to voltage; a fourth-order Bassel bandpass filter with passing frequency range 0.6 Hz - 4Hz to reject the noise signal outside the normal heart rate range; and a non-inverting op-amp with 100 gain. The schematic of the PPG circuit is shown in Fig. 6a and the complete circuit is shown in Figure. 6b. 

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture13.png)
![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture14.png)

**Figure 6. Schematic and complete circuit for PPG**

An algorithm is developed to count the number of systolic peaks, as shown in Figure. 7a, per 10 seconds then multiply by 6 to determine beats per minute (bpm). The results of bpm are shown in Figure. 7b.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture15.png)
![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/f4d69adebd0fa4907da4cfe95a877af2683d5147/4180%20Images/Picture16.png)

**Figure 7. PPG measurement and heartbeat determined from PPG**

The library for the sensor.
https://os.mbed.com/users/donalm/code/PulseSensor/

# Bluetooth
The Bluetooth hardware we use is HC-06. It can interact with the Mbed with a serial port. A PC can use Bluetooth to connect it with password 1234 and through a COM port to communicate with it.
```C++
RawSerial  dev(p9,p10);
int main()
{
    
    //pc.baud(9600);
    //dev.baud(9600);
    
    IMU.begin();
    if (!IMU.begin()) {
        pc.printf("Failed to communicate with LSM9DS1.\n");
    }
    IMU.calibrate(1);
     pc.printf("IMU end\n");
    
    PulseSensor sensor(p15, sendDataToProcessing);
    sensor.start();
   
    Thread t1(step_counter);
    Thread t2(skin_temp);
    Thread t3(hum_R);
    
    pc.printf("Main Loop\n");
    while(1) {
        
        dev.putc(0xff);
        dev.putc(temp_skin);
        dev.putc(bpm);
        dev.putc(Human_Resistance);
        dev.putc(step);
        
        dev.putc(0xff);
        Thread::wait(200);
    }
}
```

# Final Prototype
![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/main/4180%20Images/Picture18.PNG)




# Windows Application
We developed the GUI via Winform application based on the Microsoft .NET Framework 4.7.2. The entire GUI-based application is coded using C#.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/85d3c8eac39bd135902494b6f29ba58bf03e9938/4180%20Images/Picture1.png)

**Figure 8. User Interface of the Winform Application**

We use a multithreading approach to implement our application. Basically, we have two threads. One handles the GUI (data monitoring and visualization) and its user interaction activities (user-friendly buttons, dropdown boxes, graphs, etc.) The other thread is the serial port handler which sets up the serial port, polls, and manipulates the data in parallel in a while loop.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/8a24c1e9e88a3a2db95a1dc18d56540c69287661/4180%20Images/Picture2.png)

**Figure 9. Winform Application Flow Chart**

# Custom Bluetooth Communication Protocol
We designed a custom communication protocol over Bluetooth. A header flag and a tailor flag are implemented to differentiate each data packet (a set of measurements). In the case of incomplete packets, we just discard them and move forward. The data type for each measurement is **byte**.

![](https://github.com/BangBangBen/Wearable-Wireless-Bio-sensor-on-MBed/blob/8a24c1e9e88a3a2db95a1dc18d56540c69287661/4180%20Images/Picture3.png)

**Figure 9. Winform Application Flow Chart**

At last, we implemented try & catch blocks in multiple sensitive places to ensure the program would not crash when expected exceptions occur. Notice that the serial port thread needs to be killed gracefully to avoid problems, including the port being in use even after the program exits, stopping us from reusing the serial port in the same or different program.