# ENGINEERING EXPLORATION
 ## COURSE PROJECT
## TEAM INFORMATION
TEAM - 06



|SI.NO |     NAME  | USN  |   ROLL NO|E MAIL   | MOBILE NUMBER |
|------|-----------|------|----------|---------|---------------|
|01|Abhishek S Angadi|01FE21BCI004|1311|01FE21BCI004@KLETECH.AC.IN|9900527255|
|02|ANKUSH|01FE21BEC144|1341|01FE21BEC144@KLETECH.AC.IN|7411949799|
|03|PRATIKSHA NAIK|01FE21BEC143|1340|01FE21BEC143@KLETECH.AC.IN|7975751684|
|04|VAISHNAVI J AJJEVADEYARMATH|01FE21BCI019|1326|01FE21BCI019@KLETECH.AC.IN|8660262720|


## PERTINENT INFORMATION



1. Linear clock

LINK:https://youtu.be/nlWimTrtGf0

HOW DOES IT WORK:

when the unit is turned on , the stepper run the racks back until the limit switches on the left side are triggered . this sets the position to zero . the steppers then runs the racks forward until 1 is centered on the hour panel and 00 is centered on the minute panel.

Once the hour and minute is centered, the racks move forward in time. A full position move on the bottom at full speed every 5 minutes, and a full position move on the top every hour.

The momentary switches (pins 6-7) to move the racks forward by one position (about 147 steps), then continue with the clock counting.
The hour and minute movements have counters that send the bars back to the left limit switches and reset them to zero once hour has gone past 12, and the minutes have gone past 55.


IMAGE:
![WhatsApp Image 2022-05-15 at 10 14 36 PM](https://user-images.githubusercontent.com/104998831/168484143-fff2be1e-f469-4548-8486-8e2c406ffc95.jpeg)




   
![WhatsApp Image 2022-05-15 at 9 59 28 PM](https://user-images.githubusercontent.com/104998831/168483410-92046cb5-014f-4348-9ccd-eacaaffff884.jpeg)


COMPONENTS :

Panels: 6mm thick 6061 aluminum (presumably plywood would work too)

number panel : 3mm plywood

gears

Arduino mega

5v stepper motor

limit switches 4

momentary switches 2

magnifiers


MECHANISM : rack and pinion mechanism with gears


 2. TITLE-Steampunk Analog Gauge Moonphase Voltmeter Clock
          
![image](https://user-images.githubusercontent.com/105208983/168533236-f71d71d9-caf8-4891-b4d4-f4968f1dbe56.png)


 3D Model Description:
* Steampunk moonphase voltmeter clock project is based on the voltmeter clock concept.

* It is built using an old telephone box, three analog gauges, switches, a viewport and a wind-up mechanism.

* Time is presented using three different gauges(voltmeters). One is presenting hours, second minutes and third seconds. It also displays day.

* The unique feature of the clock is Steampunk, retro style telephone box.

* The time is set using the chicken head knobs and the date is set via a USB port.

* The dials are electroluminescent and are activated and dimmed by touch.

* The working clock is present in this video:
 https://youtu.be/k7PHsrUM0Pw

 Project contains:-
1. Three vintage round analog volt meters
2. A five way switch
3. Arduino Mega
4. Arduino Mega prototyping shield
5. Chronodot (Dallas 3231 real time clock board with battery backup) (www.macetech.com)
6. Micro OLED 128 by 4D systems
7. SOMO-14D sound board and amp by 4D systems
8. Three rotary encoders with pushbutton
9. Capacitive touch sensor board MPR121
10.Three small FETs to drive the gauges
11.Three trim pots to trim the PWM output to the gauges
12.Watch crystal for the viewport(29mm magnifier)
13.Clock wind up mechanism made from old clock parts
14.Small microswitch for wind up mechanism
15.Custom trim hardware
16.Electroluminescent sheet ( cA4-4S-BG )
17.Avery laser printer clear sticker sheets (15664)
18. 1.5 " diameter speaker
19.Various wires, cables, screws, grommets, caps and almost no tape or glue!
20.An early 1900s oak telephone box
21.Solder

 Steps involved:-
1) The gauges-The first to be done is to get the Arduino to move the gauges. This is really
straight forward once you figure out how many amps (milliamps) are required to move the needle to full scale.
![image](https://user-images.githubusercontent.com/105208983/168533348-43f0cc1d-bfaf-46c6-836e-7d709d481e6e.png)
![image](https://user-images.githubusercontent.com/105208983/168533364-e469c628-57cf-42b9-a305-0f2022a0401b.png)


2) Make It Tick-Now that the gauge is moving, let's make it tick in the very simplest of
ways. The following piece of code just delays for a second and then calls a function that updates the gauge. The gauge update routine just increments a PWM value by 4 counts and then outputs it to the gauge. This repeats until the PWM value exceeds 240 at which point it is set t to zero to return the gauge needle and the process repeats........ 
![image](https://user-images.githubusercontent.com/105208983/168487070-1a34bf8c-c522-48f7-b204- b5e51f3229bb.png)

3) The Real Time Clock Chip-Now that the gauges are working you need some code to make a clock.
Really convenient little board called the chronodot that contains the DS3231 chip, battery slot, battery and circuitry in a dip format board. Very convenient. You don't have to use this, as a matter of fact, the first one I set up I used the DS3231 chip soldered to an SOIC to DIP adapter board and a separate battery holder. I like the chronodot much better because it is all integrated and ended up being much smaller too.
 ![image](https://user-images.githubusercontent.com/105208983/168487027-6ff07dab-14cd-4089-b519- dfdf1506b3bd.png)

4) The Real Time Clock (RTC)-What you want to do here is to connect the chronodot to a suitable
power source and to the Arduino, upload a piece of code to the arduino and get it talking to the DS3231. There's a schematic below that should get you hooked up right away. You don't have to connect the square wave pin now for this code to work. We'll use it later to get the gauges ticking.
![image](https://user-images.githubusercontent.com/105208983/168533457-e6e311f9-2798-4ccf-8b92-5df41ee7b4bb.png)
![image](https://user-images.githubusercontent.com/105208983/168533482-d4d2f5b9-bdbd-495a-8a28-3ba46132ccf5.png)


5) Another Step Closer to Putting It All Together-Now that we can read the time from the RTC
and we can move the gauges with PWM, we need to convert the reading from the clock chip into pwm values so that the gauges read hours minutes and seconds. I decided that I would read the RTC and update the gauges every second. 
![image](https://user-images.githubusercontent.com/105208983/168533538-eb7f0d98-8523-4610-9763-c30e7a777670.png)


6) The Rotary Encoders-The rotary encoders are used primarily to set the time, but are useful
for other things as well. They have a momentary normally open pushbutton built into them too. With three of them, we can read combinations of button presses, rotary motion with and without the button pressed etc. Very cool little encoders. 
![image](https://user-images.githubusercontent.com/105208983/168533600-aaea2769-dfc2-4618-aceb-f8bae562ecd5.png)


7) Using the Rotary Encoders to Set the Hours

 Source of information-
https://www.instructables.com/Steampunk-Analog-Gauge-Moonphase-Clock/

 Related images-
![image](https://user-images.githubusercontent.com/105208983/168533749-ae484cca-fe01-4794-9a3b-50a72afd8110.png)
![image](https://user-images.githubusercontent.com/105208983/168533765-07bd206c-039c-45af-9153-80db133a19f9.png)
![image](https://user-images.githubusercontent.com/105208983/168533784-dde3d83e-ba17-46d2-a358-e7420775a548.png)
![image](https://user-images.githubusercontent.com/105208983/168533806-21dfc338-47f9-420d-b82d-0fb9ba56f134.png)
![image](https://user-images.githubusercontent.com/105208983/168533842-7733e204-860e-4973-8753-c00f8d014fd2.png)
![image](https://user-images.githubusercontent.com/105208983/168533862-9a7f96cc-dd2a-4662-af14-6d6b8a60bdbe.png)


 For more details visit- https://www.instructables.com 


3.  TITLE: PENDULUM CLOCK

    LINK: https://youtu.be/K4uU1BzkiH0 

    How does it work  :  Every mechanical clock needs energy to run. Winding your clock actually winds an internal mainspring. When the mainspring slowly unwinds, it puts a series of parts in motion which results in the turning of the gears. Perhaps the most important component inside a mechanical clock is known as the escapement.

    Most of the mechanical clocks work on the principle of forced harmonic oscillation using a simple pendulum or a spring mass loaded system

   VIDEO/IMAGE:

![image](https://user-images.githubusercontent.com/104998831/168459459-107e9ceb-4531-43d0-acf6-b3ac4d5caedc.png)


  COMPONENTS: 

  Gear train

  mainspring

  balance wheel

  pendulum

  moon phase dial

  clock hands

  stepper motor
  
  MECHANISM: it works on gear mechanism

4. TITLE: GEAR CLOCK

  LINK: https://youtu.be/sqGwIec4I80

  How does it work: it works on the principle of gear mechanism and shows time accordingly 
  

  IMAGE/VIDEO : 
![image](https://user-images.githubusercontent.com/104998831/168459910-97b89d7d-e152-410f-a42e-6b222f1f0600.png)
 

  COMPONENTS :

  Arduino mega

  Stepper motor

  breadboard

  gears


 MECHANISM:

 It works on the principle of gear mechanism where there are 3 compound gears showing timing in an analog clock using arduino

5. TITLE: Mechanical Chain Clock



## link(Source)-https://www.instructables.com/Chain-Clock/


![mechanical clock](https://user-images.githubusercontent.com/105104772/167862006-908f06fe-a36a-41df-8a6f-b1c35eca3b5e.jpg)


 # PCB Prototype

![mechanical clock 1](https://user-images.githubusercontent.com/105104772/167862933-b28a7ebb-f1fe-4df2-a412-73d969168e22.jpg)

![mechanical clock 2](https://user-images.githubusercontent.com/105104772/167863921-a1c7fa10-67fe-45e0-bdbc-4ea42eaa81b8.jpg)
  






  







































































































    