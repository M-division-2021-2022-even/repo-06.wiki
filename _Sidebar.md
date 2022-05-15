 # Steampunk Analog Gauge Moonphase Voltmeter Clock

   
![image](https://user-images.githubusercontent.com/105208983/168484791-1d2b177d-0af6-4896-8ac8-72dcf8759a0c.png)

   
## 3D Model Description:

* Steampunk moonphase voltmeter clock project is based on the voltmeter clock concept.
* It is built using an old telephone box, three analog gauges, switches, a viewport and a wind-up 
  mechanism.
* Time is presented using three different gauges(voltmeters). One is presenting hours, second minutes 
  and third seconds. It also displays day.
* The unique feature of the clock is Steampunk, retro style telephone box.
* The time is set using the chicken head knobs and the date is set via a USB port.
* The dials are electroluminescent and are activated and dimmed by touch. 

   ### The working clock is present in this video:
       https://youtu.be/k7PHsrUM0Pw

## Project contains:-
   1) Three vintage round analog volt meters
   2) A five way switch
   3) Arduino Mega 
   4) Arduino Mega prototyping shield
   5) Chronodot (Dallas 3231 real time clock board with battery backup) (www.macetech.com)
   6) Micro OLED 128 by 4D systems
   7) SOMO-14D sound board and amp by 4D systems
   8) Three rotary encoders with pushbutton
   9) Capacitive touch sensor board MPR121 
  10) Three small FETs to drive the gauges
  11) Three trim pots to trim the PWM output to the gauges
  12) Watch crystal for the viewport(29mm magnifier)
  13) Clock wind up mechanism made from old clock parts
  14) Small microswitch for wind up mechanism
  15) Custom trim hardware
  16) Electroluminescent sheet (  cA4-4S-BG )
  17) Avery laser printer clear sticker sheets (15664)
  18) 1.5 " diameter speaker 
  19) Various wires, cables, screws, grommets, caps and almost no tape or glue!
  20) An early 1900s oak telephone box
  21) Solder
  
 ##  Steps involved:-
   1. ### The gauges-The first to be done is to get the Arduino to move the gauges. This is really 
      straight forward once you figure out how many amps (milliamps) are required to move the needle 
      to full scale. 
 
![image](https://user-images.githubusercontent.com/105208983/168487103-22369ecc-e20f-4491-8e51-bac5fca99b37.png)

   2. ### Make It Tick-Now that the gauge is moving, let's make it tick in the very simplest of 
      ways. The following piece of code just delays for a second and then calls a function that 
      updates the gauge. The gauge update routine just increments a PWM value by 4 counts and then 
      outputs it to the gauge. This repeats until the PWM value exceeds 240 at which point it is set t 
      to zero to return the gauge needle and the process repeats........ 
     ![image](https://user-images.githubusercontent.com/105208983/168487070-1a34bf8c-c522-48f7-b204- 
     b5e51f3229bb.png)

   3. ### The Real Time Clock Chip-Now that the gauges are working you need some code to make a clock. 
      Really convenient little board called the chronodot that contains the DS3231 chip, battery slot, 
      battery and circuitry in a dip format board. Very convenient. You don't have to use this, as a 
      matter of fact, the first one I set up I used the DS3231 chip soldered to an SOIC to DIP adapter 
      board and a separate battery holder. I like the chronodot much better because it is all 
      integrated and ended up being much smaller too. 
      ![image](https://user-images.githubusercontent.com/105208983/168487027-6ff07dab-14cd-4089-b519- 
      dfdf1506b3bd.png)

   4. ### The Real Time Clock (RTC)-What you want to do here is to connect the chronodot to a suitable 
      power source and to the Arduino, upload a piece of code to the arduino and get it talking to the 
      DS3231. There's a schematic below that should get you hooked up right away. You don't have to 
      connect the square wave pin now for this code to work. We'll use it later to get the gauges 
      ticking.

 ![image](https://user-images.githubusercontent.com/105208983/168487240-f836df44-3a32-4351-9cb1-7f3211cb649b.png)
![image](https://user-images.githubusercontent.com/105208983/168487256-4b726748-b93a-4baa-a3bc-5a5c3a647ba8.png)
  
   5. ### Another Step Closer to Putting It All Together-Now that we can read the time from the RTC 
      and we can move the gauges with PWM, we need to convert the reading from the clock chip into pwm 
      values so that the gauges read hours minutes and seconds. I decided that I would read the RTC 
      and update the gauges every second.
![image](https://user-images.githubusercontent.com/105208983/168487476-016d61b6-7144-470f-86e8-1cf8698387bd.png)

   6. ### The Rotary Encoders-The rotary encoders are used primarily to set the time, but are useful 
      for other things as well. They have a momentary normally open pushbutton built into them too. 
      With three of them, we can read combinations of button presses, rotary motion with and without 
      the button pressed etc. Very cool little encoders.
![image](https://user-images.githubusercontent.com/105208983/168487652-491f3ba0-9711-4953-afca-1de52c909a6c.png)

   7. Using the Rotary Encoders to Set the Hours
   
## Source of information-
   https://www.instructables.com/Steampunk-Analog-Gauge-Moonphase-Clock/
    

## Related images-
   
![image](https://user-images.githubusercontent.com/105208983/168487757-bc2e9d30-30b6-4ea6-a4c3-da81e0d1b693.png)
![image](https://user-images.githubusercontent.com/105208983/168487772-eb319957-5298-44f4-8692-cedca9ceb478.png)
![image](https://user-images.githubusercontent.com/105208983/168487783-7d8982a9-f9ae-43a6-9971-8cf28b9e30fc.png)
![image](https://user-images.githubusercontent.com/105208983/168487793-cb72938b-982f-492e-8245-28fe2e71ce8f.png)
![image](https://user-images.githubusercontent.com/105208983/168487812-543bde23-f819-4554-a3b7-e2c3efcb3957.png)
![image](https://user-images.githubusercontent.com/105208983/168487820-17db935c-214e-4168-9c6d-d34afecc010c.png)
![image](https://user-images.githubusercontent.com/105208983/168487821-45c62225-7782-45a4-b727-d3f4d1af7b49.png)
![image](https://user-images.githubusercontent.com/105208983/168487835-50a0c2fc-2284-44a3-b885-54e5bb427bc2.png)
![image](https://user-images.githubusercontent.com/105208983/168487842-807f5e6a-a153-4eaf-b9ed-3efa0770f501.png)
![image](https://user-images.githubusercontent.com/105208983/168487849-5138b629-3468-4e13-b615-15af970ef96d.png)
![image](https://user-images.githubusercontent.com/105208983/168487857-714d0d19-deea-4526-b469-5bbd7acf493e.png)
![image](https://user-images.githubusercontent.com/105208983/168487863-6a74c91c-e4a8-4718-8ce7-ffb0cb256dc3.png)
![image](https://user-images.githubusercontent.com/105208983/168487870-cd4b6b2b-6020-4ffd-ae9e-e25c2dfea01b.png)
![image](https://user-images.githubusercontent.com/105208983/168487880-ca608134-ab4c-4881-a09f-6ca665c70d96.png)


## For more details visit- https://www.instructables.com





     

