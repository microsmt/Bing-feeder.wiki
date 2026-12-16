# Introduction
Bing Feeder V485 is an enhanced version of V3, Here are the changes from the V3 version:
1. RS485 bus is used for communication between the feeder controller and feeders. It saves a lot of cables, making the feeder system much more convenient and tidy.
2. An LED digital tube display is used to show the feeder address and step count, which is very intuitive. The V485 supports up to 99 feeder addresses and a maximum of 99 forward steps per trigger.
3.The V485 version no longer uses the MEGA2560 as the feeder controller. Instead, it uses the ESP32-C3. You can also network two ESP32-C3 modules via the ESP-NOW wireless communication protocol to realize remote control of the feeders within 10 meters.
## Finished feeder
<img src="https://github.com/microsmt/picture/raw/main/V485-20261021-800-0.jpg" width="800" alt="alt">

<img src="https://github.com/microsmt/picture/raw/main/V485-20261021-800-1.jpg" width="800" alt="alt">

<img src="https://github.com/microsmt/picture/raw/main/V485-20261021-800-2.jpg" width="800" alt="alt">

# 3D‑printed parts
## 3D parts  of  8mm  feeder
<img src="https://github.com/microsmt/picture/raw/main/V485-20261021-800-4.1.jpg" width="800" alt="alt">

### Parts List
1. 45T gear, Qty: 1
2. 55T gear, Qty: 1
3. Bing feeder 8mm-V485 Spring support plate, Qty: 1
4. Bing feeder 8mm-V485 tape cover, Qty: 1
5. Bing feeder 8mm-V485 main, Qty: 1
6. Bing feeder 8mm-V485 PCB cover, Qty: 1
7. Bing feeder 8mm-V485 Sprocket cover, Qty: 1
8. Bing feeder 8mm-V485 trigger cover, Qty: 1
9. Spool hook (A version), Qty: 1
10. Switching trigger, Qty: 1
11. 0.7m-10W-13L worm, Qty: 1
12. 0.7m-15T-6mm gear, Qty: 1
13. 0.7m-16T-6mm gear, Qty: 1
14. 16T gear bracket, Qty: 1
15. Bing feeder-V485 Worm motor support, Qty: 1

## 3D parts of 12/16/24mm  feeder
<img src="https://github.com/microsmt/picture/raw/main/V485-20261021-800-5.jpg" width="800" alt="alt">

### Parts List
1. 12mm-Switch cover.STEP
2. 12mm-Switching trigger.STEP
3. 12mm-tape cover.STEP
4. 45T.STEP
5. 55T.STEP
6. V485- 12mm -main body.STEP
7. V485- 12mm-PCB cover.STEP
8. 0.7m-10W-13L-worm.STEP
9. 12mm 16T gear bracket.STEP
10. 12mm-0.7m-15T-10mm-gear.STEP
11. 12mm-0.7m-16T-10mm-gear.STEP
12. V485-12mm-Worm motor support.STEP
<br>
<br>
<img src="https://github.com/microsmt/picture/blob/main/1027%2045T.jpg" width="800" alt="alt">

# Assembly
## Assembly of the 8mm Feeder
## Step 1  
1. Start assembling the spring platform. 
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-1-2.jpg" width="800" alt="alt">

<img src="https://github.com/microsmt/picture/raw/main/V485-20261021-800-11-2.jpg" width="800" alt="alt">

## Step 2
2. Install the  feed N30 motor.
<br> 
<img src="https://github.com/microsmt/picture/blob/main/V485-20261021-800-10.1.jpg" width="800" alt="alt">

## Step 3
3. Install the sprocket.
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-4-1.jpg" width="800" alt="alt">

## Step 4
4. Install the 55T and  18T gear.(Please apply solid lubricant to the metal gears to reduce noise and extend service life.
<br> 
Note: The raised face (side A) of the 55T gear needs to match the one in the image to reduce the friction between it and the cover plate. For the 12/16/24mm feeders, this issue does not exist.
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-30-8-1216.jpg" width="800" alt="alt">

## Step 5
5. Install the tape cover.
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-31.jpg" width="800" alt="alt">
<br> 
How to  replace  tape
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-33.jpg" width="800" alt="alt">

## Step 6
6. Install the Switching trigger.
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-34.jpg" width="800" alt="alt">

## Step 7
7. Start assembling the film peeler.
<br> 
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-35.jpg" width="800" alt="alt">
<br>
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-36.jpg" width="800" alt="alt">

## Step 8
8. Install the spool-hook-A.
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-37.jpg" width="800" alt="alt">

## Step 9 
9. Install the magnets.
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-38.jpg" width="800" alt="alt">
<br> 

## Electrical connection  8mm

## Step 1 
Install electronic components.
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-39.jpg" width="800" alt="alt">

## Step 2
1.wire connection.
<img src="https://github.com/microsmt/picture/blob/main/V485-20261025-800-40-12.jpg" width="800" alt="alt">
<br> 

2. Cable routing.
<img src="https://github.com/microsmt/picture/blob/main/V485-K17.jpg" width="800" alt="alt">
<img src="https://github.com/microsmt/picture/blob/main/V485-K16.jpg" width="800" alt="alt">
<br> 

##  Assembly of the 12/16/24mm Feeder
1.Only the three parts marked by red arrows differ in installation method from the 8 mm feeder; all other parts are exactly the same.
<br> 
<img src="https://github.com/microsmt/picture/blob/main/V485-K23.jpg" width="800" alt="alt">
<br> 

# Controller and Bus PCB
## Step 1 
1. Install V485 feeder controller.
<img src="https://github.com/microsmt/picture/blob/main/V485-K1-2.jpg" width="800" alt="alt">

## Step 2
1. Install long PCB.(480mm)
*  Fix it to the bracket with double-sided tape. (The 120Ω resistor does not need to be installed)
<img src="https://github.com/microsmt/picture/blob/main/V485-K3.jpg" width="800" alt="alt">
<br> 
<br> 
*  Solder the left terminal and connect the cable.
<img src="https://github.com/microsmt/picture/blob/main/V485-K4-1.jpg" width="800" alt="alt">
<br>
<br> 
*  Solder the right terminal and connect the cable.
<img src="https://github.com/microsmt/picture/blob/main/V485-K6-1.jpg" width="800" alt="alt">

## Step 3
1. Install short PCB.(180mm*3)
*  Since the 480mm-long PCB can only be shipped together with the PNPV3 and cannot be shipped separately, if you purchase the V485 feeder upgrade kit separately, you will receive 6 pieces of 180mm-long PCB, and then you need to connect them into 2 pieces of 480mm-long PCB. (The 120Ω resistor does not need to be installed)

*  Method 1: Connect the PCBs directly with solder.
<img src="https://github.com/microsmt/picture/blob/main/V485-K8.jpg" width="800" alt="alt">
<br>
<br> 
*  Method 2: Connect the PCBs with connectors.
<img src="https://github.com/microsmt/picture/blob/main/V485-K12.jpg" width="800" alt="alt">
<br>
<br> 
*  Install the V485-8mm feeder slot — 1-bit space to avoid the protrusion at the connection point.
<img src="https://github.com/microsmt/picture/blob/main/V485-K19.jpg" width="800" alt="alt">

# Operating command
## Step 1 
Short press Button 1 (<1s): feeder advances once.\
Long press Button 1 (>3s): LED fast blinks, enter step setting mode. Press Button 1 / 2 to increase / decrease steps.\
Long press Button 1 (>3s) again: exit setting mode.
<br>
<br> 
Long press Button 2 (>3s): LED fast blinks, enter address setting mode. Press Button 1 / 2 to change feeder address; address is displayed on LED display.\
Long press Button 2 (>3s) again: exit setting mode.
<img src="https://github.com/microsmt/picture/blob/main/V485-K21.jpg" width="800" alt="alt">


## Step 2 
1. Connect the expansion board to 7V DC power first, then connect the USB port of ESP32-C3 to the computer. (Note: If the sequence is reversed, the ESP32-C3 will not start up; its operation indicator will stay on steadily instead of blinking slowly.)
<img src="https://github.com/microsmt/picture/blob/main/V485-K22.jpg" width="400" alt="alt">
<br>
<br>
2. The control command for V485 V3 feeder is very simple. There is only one command: M600 N? F?. Where N is the address and F is the number of steps for each advance. The result of each execution will be shown on the feeder's LED display. It is completely independent and has nothing to do with the steps set via the feeder buttons. 
<br>
<br>
3. This video shows how to set up the controller(MEGA2560&Esp32c3) in OpenPnP.    https://youtu.be/yOZyKi5iBcY. 
<br>
<br>
4. This video shows how to set up a  bing feeder  (V485&V3) in OpenPnP. https://youtu.be/cWXWFRQNI8M . 

For OpenPnP, there is no difference between the V485 and V3 versions of the feeder — they both use the same commands.

# Wireless Controller (Optional)
