****# 3  Steampunk Analog Gauge Moonphase Voltmeter Clock

![image](https://user-images.githubusercontent.com/105208983/168519473-2c485d63-c3d2-4d98-84f2-0c6f0292fba1.png)


## 3D Model Description:
* Steampunk moonphase voltmeter clock project is based on the voltmeter clock concept.

* It is built using an old telephone box, three analog gauges, switches, a viewport and a wind-up mechanism.

* Time is presented using three different gauges(voltmeters). One is presenting hours, second minutes and third seconds. It also displays day.

* The unique feature of the clock is Steampunk, retro style telephone box.

* The time is set using the chicken head knobs and the date is set via a USB port.

* The dials are electroluminescent and are activated and dimmed by touch.

## The working clock is present in this video:
 https://youtu.be/k7PHsrUM0Pw

## Project contains:-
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
11. Three trim pots to trim the PWM output to the gauges
12. Watch crystal for the viewport(29mm magnifier)
13. Clock wind up mechanism made from old clock parts
14. Small microswitch for wind up mechanism
15. Custom trim hardware
16. Electroluminescent sheet ( cA4-4S-BG )
17. Avery laser printer clear sticker sheets (15664)
18. 1.5 " diameter speaker
19. Various wires, cables, screws, grommets, caps and almost no tape or glue!
20. An early 1900s oak telephone box
21. Solder

## Steps involved:-
1. ### The gauges-The first to be done is to get the Arduino to move the gauges. This is really
straight forward once you figure out how many amps (milliamps) are required to move the needle to full scale.
![image](https://user-images.githubusercontent.com/105208983/168519812-7815c147-7649-4a1d-95dd-8607b52a6853.png)
![image](https://user-images.githubusercontent.com/105208983/168519827-1b3e3172-e4c4-4248-8335-8441d5aa7363.png)


2. ### Make It Tick-Now that the gauge is moving, let's make it tick in the very simplest of
ways. The following piece of code just delays for a second and then calls a function that updates the gauge. The gauge update routine just increments a PWM value by 4 counts and then outputs it to the gauge. This repeats until the PWM value exceeds 240 at which point it is set t to zero to return the gauge needle and the process repeats........ 
![image](https://user-images.githubusercontent.com/105208983/168519879-3d551931-c74a-4521-82e9-3e9902d6d414.png)


3. ### The Real Time Clock Chip-Now that the gauges are working you need some code to make a clock.
Really convenient little board called the chronodot that contains the DS3231 chip, battery slot, battery and circuitry in a dip format board. Very convenient. You don't have to use this, as a matter of fact, the first one I set up I used the DS3231 chip soldered to an SOIC to DIP adapter board and a separate battery holder. I like the chronodot much better because it is all integrated and ended up being much smaller too. 
![image](https://user-images.githubusercontent.com/105208983/168487027-6ff07dab-14cd-4089-b519- dfdf1506b3bd.png)

4. ### The Real Time Clock (RTC)-What you want to do here is to connect the chronodot to a suitable
power source and to the Arduino, upload a piece of code to the arduino and get it talking to the DS3231. There's a schematic below that should get you hooked up right away. You don't have to connect the square wave pin now for this code to work. We'll use it later to get the gauges ticking.
![image](https://user-images.githubusercontent.com/105208983/168519934-d4a43b6b-27b2-425f-9707-02b50548c456.png)
![image](https://user-images.githubusercontent.com/105208983/168519945-0d2326a2-6676-4669-886f-caf96c5464af.png)


5. ### Another Step Closer to Putting It All Together-Now that we can read the time from the RTC
and we can move the gauges with PWM, we need to convert the reading from the clock chip into pwm values so that the gauges read hours minutes and seconds. I decided that I would read the RTC and update the gauges every second. 
![image](https://user-images.githubusercontent.com/105208983/168519996-2fbfae41-54d3-46bb-a64d-4884e510f846.png)


6. ### The Rotary Encoders-The rotary encoders are used primarily to set the time, but are useful
for other things as well. They have a momentary normally open pushbutton built into them too. With three of them, we can read combinations of button presses, rotary motion with and without the button pressed etc. Very cool little encoders. 
![image](https://user-images.githubusercontent.com/105208983/168520048-e3bc7add-9a8b-4ef1-be50-5e7b060d1e8b.png)


7. ### Using the Rotary Encoders to Set the Hours

## Source of information-
https://www.instructables.com/Steampunk-Analog-Gauge-Moonphase-Clock/

## Related images-
![image](https://user-images.githubusercontent.com/105208983/168519459-66c91aef-73fd-4112-9912-887d5307967d.png)
![image](https://user-images.githubusercontent.com/105208983/168519536-cdd617da-7bd0-475a-a573-9cd7921a4d9b.png)
![image](https://user-images.githubusercontent.com/105208983/168519556-b4d867ec-c621-4bb3-979d-acf187b5193c.png)
![image](https://user-images.githubusercontent.com/105208983/168519575-6f5275e6-d3f4-40f1-a6d4-22b6a593ac67.png)
![image](https://user-images.githubusercontent.com/105208983/168519594-82f5ba5c-4a4b-45ec-94ee-65ab29fada63.png)
![image](https://user-images.githubusercontent.com/105208983/168519619-37e493a0-941e-4efd-94ff-a87a21aa918f.png)
![image](https://user-images.githubusercontent.com/105208983/168519636-81ac4f5d-8aca-4581-9fdf-1874ff7ac59e.png)
![image](https://user-images.githubusercontent.com/105208983/168519648-790c4631-065d-4c10-9e93-ab3afbf47565.png)
![image](https://user-images.githubusercontent.com/105208983/168519660-ff6573ef-3400-4756-b4e6-dd9ebe89c3c4.png)
![image](https://user-images.githubusercontent.com/105208983/168519673-eba59592-80ad-400f-91bd-6d54d94f3995.png)
![image](https://user-images.githubusercontent.com/105208983/168519696-7d0759d0-9721-47a9-a439-e4f310dc69b9.png)
![image](https://user-images.githubusercontent.com/105208983/168519717-117a597e-822e-46c3-a40b-e37abcb1fb2b.png)


## For more details visit- https://www.instructables.com