# Nova 1 Model Rocket

So this is Nova 1 Model Rocket's Github Repo. Basically i am builing a model rocket for the Phantom project. The body, the fins, the parachute, the flight computer, all of it. and i wanted to actually understand how it flies and why it flies straight and how high it goes and stuff like that.

![openrocket-scrnshot](image.png)

## What it is

It is a model rocket, 32.25 inch long and 2.15 inch wide. without the motor it is 448 g, with the motor it is 577 g. it uses a G80-10T motor. That motor has a 10 second delay, which is important because that delay is what pops the parachute out. It is not when the motor ignites or anything, it is 10 seconds after burnout, and in OpenRocket the best delay was 10.5 seconds so 10 is pretty much right.

In OpenRocket it goes to 927 m apogee. max speed is 199 m/s and max acceleration is 177 m/s2. stability is 1.71 cal, which basically means the center of pressure is behind the center of gravity by enough that it should fly straight and not tumble. CG is 21.057 inch and CP is 24.73 inch. So yeah it should go straight if the fins are straight and everything is built straight.

The nose cone is parabolic, 8 inch long, made for ASA filament. There are 3 fins, they are clipped delta fins. Root is 5.5 inch, tip is 2 inch, span is 3.5 inch. The parachute is 30 inch, top flight recovery, with a 7 ft kevlar shock cord. The whole rocket is meant to be 3D printed in ASA on the outside.

![cad-scrnshot](image-1.png)

## The Flight Computer

The flight computer is a Raspberry Pi Pico W with a BMP390 barometer and a MPU6050 accelerometer and gyro. Tt logs to the onboard flash, no SD card for now. Power is a 1S 3.7V LiPo, 400 to 500 mAh. There is also a buzzer and a LED and a switch on the board.

One thing i learned is the avionics bay needs vent holes or the barometer just reads wrong. because if it is sealed it cannot sense the outside air pressure. so there are three 0.10 inch vent holes, 120 degrees apart, just for the barometer, not in the ship 1 but i have updated them already.

The flight computer is supposed to log altitude and acceleration, detect apogee, and beep after landing so i can find it. The parachute is still the motor delay, the computer does not pop the parachute in v1.

![kicad-scrnshot1](<Screenshot 2026-11-29 142912.png>) ![kicad-scrnshot2](<Screenshot 2026-11-29 142855.png>)

## What I checked

I ran it in Openrocket a lot and i also ran a cfd sim in imScale at 100 m/s. that sim gave drag 14.11 N and Cd 1.01. Most of that drag is pressure drag, like 74.5 percent, the rest is viscous drag. So it is not super sleek, but it is ok. Openrocket said Cd 0.424, SimScale said 1.01, so real drag is probably higher than OpenRocket thinks. I am not changing the CAD just for that, i will check the real weight later and put that back into OpenRocket.

## Whats in this repo

Cad folder has the Assembly file, and part 1 to part 16 step files. That is the full rocket in Onshape exported out.

KiCad folder has the schematic and the PCB. that is files.kicad_sch and files.kicad_pcb and the project files.

Open Rocket folder has Nova 1 Model Rocket v1.ork. that is the sim with all the parts and the G80 motor and the parachute and everything.

Firmware folder is new. firmware is next, it is not finished yet. First i am doing blink and beep and button, then BMP390, then MPU6050, then altitude, then logging to flash, then the flight state machine, then bench testing it all together.

## What is next

Firmware first, then bench test the logger a bunch of times, then figure out a legal launch site, then actually fly it. I was hoping for 500 m at first, so even 800 m would be a huge win for me.