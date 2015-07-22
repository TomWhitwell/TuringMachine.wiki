Testing in standalone doepfer mini case. 

Seq output looks cleaner than Pressure Points 

Noise Generator 

R32 is 1k 
Minimum trimmer setting: 
Attenuates to zero 

Maximum:
Absolute peaks after a couple of minutes  
+9.84v  
-9.52v  
Average: 1mv  

Calibrate:   
Clock at 1khz, 16 steps   
Main knob positions:    
Extreme CW and CCW = no audible changes for 1m   
3pm and 1pm = 10-30 changes in 1 minute   
Noon = white noise   
NB: Smooth transition between solid tone and white noise   
Noise output after calibration:   
Absolute peaks after 1 minute:   
+ 10.1v  
- 9.52v  
Average + 5.12  
Average - 5.02  
Overall average 22.5mv   

IDEA: It's operating close to limits of op amps. Reduce voltages at comparator, to make it all more stable.   
ie: Reduce R6 to reduce the overall CV input levels   
Simulation: Reduce R6 to 50k, voltage from knob swings between -4 to +4  
[Test circuit simulation](http://lushprojects.com/circuitjs/circuitjs.html?cct=$+1+0.000005+10.200277308269968+50+5+43%0Aa+224+176+352+176+0+15+-15+1000000%0Aa+432+192+576+192+0+15+-15+1000000%0Ar+224+112+352+112+0+50000%0Aw+224+112+224+160+0%0Aw+352+112+352+176+0%0A174+112+128+144+256+0+50000+0.9950000000000001+Resistance%0Ar+112+128+112+64+0+10000%0Ar+112+256+112+320+0+10000%0AR+112+64+64+64+0+0+40+12+0+0+0.5%0AR+112+320+64+320+0+0+40+-12+0+0+0.5%0AR+432+256+496+256+0+1+120+8+0+0+0.5%0Aw+432+208+432+256+2%0Aw+352+176+432+176+2%0Aw+576+192+624+192+2%0Aw+144+160+144+192+2%0Ag+224+192+224+240+0%0Ar+352+240+352+336+0+100000%0Ag+352+336+352+384+0%0Ar+144+160+224+160+0+100000%0As+352+176+352+240+0+0+false%0A)

R6 changed to 47K   
Recalibrate as above  
Noise output after calibration:   
Absolute peaks after 1 minute: 
+ 3.4v  
- 2.92v  
Average 2.17  
Average -2.06  

Overall average 6.57mv  