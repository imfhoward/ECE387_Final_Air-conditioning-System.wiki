Welcome to the ECE387_Final wiki!

# Air conditioning System

## Where does this idea come from?
Since I live off-campus, I often go to those small gyms near the apartments’ office. Many times, during my workout, I feel lack of the oxygen. The situation usually become better when I move to an open space with plenty of fresh air. I did some research online and I found many people who have the same problem that I was facing. So, I want to come up with a solution to solve the air conditioning problem in the gem. 

## Video Demo:
Project Demo: https://youtu.be/VhfUCdL6OvY

Android APP Demo: https://youtu.be/CYVaD-rGtdw

## Parts I used:
- Air quality sensor
- Barometer
- Temperature & Humidity Sensor
- Step Motor
- Servo Motor
- LCD Screen
- Wi-Fi Module
### Total cost: 105$

## Completed objects:
1. Data capturing from each individual sensor
2. Data analyzing with multiple factor
3. Mobile app with user interface
4. Data transferring between smartphone and sensors

## Technical issues I met during the project:
1. Serial communication between Arduino board and Wifi module.
Way to solve: 
When use serial communicating between two boards, choose different serial frequency to transmit data. Delay in each loop may also effect the data transmitting process. 

2. Pin Number on Wifi module.
Note:
You can not use the pin Name on the NodeMCU directly in the Arduino program. They system will not recognize it! The correct pin number to put in should be the number after GPIO
![](https://storage.googleapis.com/stateless-www-faranux-com/2016/12/PINOUT-NodeMCU-1_1.8-1024x569.png)

3. Sensor works on the Arduino uno or mega might not work on other boards like due
Note:
Double check if the board you want to use support the sensor you need!

4. Energy consumption
Note:
Make sure you have enough power goes into the system. I suggest that put no more than three sensor on each power line. They might not have enough power to work at the same time. It is important to consider the power distribution a head of time, and maybe add additional power source if needed.
