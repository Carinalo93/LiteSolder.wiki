#### Table of Contents  
* [Overview](#Overview)
* [Setup](#Setup)  
* [Step by step instructions for the dispensing process](#Step-by-step-instructions-for-the-dispensing-process)
* [Good to know](#Good-to-know)

## Overview

To get started with the LiteSolder programm it's useful that you have understand the LitePlacer. All instructions to use the LiteSolder dispense mode are described in this manual. To use the place mode, you have to read the manual on the [LitePlacer Homepage](https://www.liteplacer.com/using-the-machine/).

With "mode select" you can change between place and dispense mode. You can see it in the picture below in the red circle. By clicking on it, the setup of the motor A (Dispense) or A (Place) will be loaded into the textboxes (red rectangle) on the "Basic Setup" page of the program. It can only be loaded when the machine is connected to the TinyG because the textboxes load the values ​​directly from it.

![prgstart](https://user-images.githubusercontent.com/44228694/52345047-95ab6780-2a1c-11e9-8947-3c57b1a6f098.PNG)

If you click on the tab "LiteSolder" you can see two different setup cards for both modes. Here you can type in the parameters of the steppermotor and they will be saved. In the picture below you can see the GUI with the parameters that we used. Above you can type in the parameters for the solder operation. Here are also some parameters for example but be careful, you have to do the calibration for your individual system!

![prglitesolder](https://user-images.githubusercontent.com/44228694/52345048-97752b00-2a1c-11e9-98a4-518c0cd685bf.PNG)

## Setup

After [Hardware Setup & Wiring](Hardware-Setup-&-Wiring) you have to setup the  parameters of the steppermotor first. Note that you have to switch the mechanical switch to **dispense mode** and also switched in the programm 
to prevent errors during the setup. Note the you have to press ENTER everytime you type in a value in a textbox!


### Motor Setup
***


**Acceleration and speed** have the same value "50" in the example. They must not be too high, otherwise the spindle would be moved too fast. It's not necessary to move the spindle so fast, because it does not move very far anyway (at most 0.2 mm + 0.001 mm in this example to dispense an amount of solderpaste).

**Microsteps** should be on 8, to get the best resolution. Theoretically the smallest possible distance the spindle can move is 0,0004 mm (with a spindle with a slope of 0,635 mm/rev) but the program only accepts values higher than 0,001 mm. The feed can be entered in the textbox "Value" in the "Solder Operations".

The **step angle** of the steppermotor is 1,8 degree.

**Travel per revolution** is 0,635 mm/rev (slope of spindle).


### Dispense Setup
***


After you have finished the setup of the motor, there are a few more things you should parameterize in the "Solder Operations". It's important to keep the order here! You need to do these steps everytime when changing the PCB height, put the cartridge back in the device after cooling or change the position from the PCB.

In the **"Calibration"** you can find the parameter "Z-Switch height". You need a switch (picture below) with a measured switching point height which makes a "click" when you push it. Type in that measured height in the textbox.

![switching point](https://user-images.githubusercontent.com/44228694/52581386-e9f28500-2e2a-11e9-82a1-55e79beedcc6.png)

When you click on the button "Measure Z" (with cartridge inserted) you  will be guided through the **z-calibration** using the switch (place that switch on the PCB and jog the nozzle above it with x-y-movements). After that you will get a value in the textbox "Nozzle to PCB". The "Dispense Parameter" "Offset" specifies the distance between the nozzle and the PCB during dispensing. You can change this value to control the soldering process later.

After that you can click (read the whole paragraph before you do that!) on the button "Measure XY" to **calibrate the exact position of the nozzle** to get accurate results. **Make sure you've done the z-calibration before!!!** Otherwise it's possible that the nozzle crashes in the board. Before "Measure XY" works, you have to jog the spindle down until the solderpaste comes out. Do this with small movements (Relative coordinates and A-Axis down with positive values) to prevent timeouts and the complete emptying of the cartridge. Then press "Retract" (0,2 mm for example is a good value) to release the pressure. Clean the nozzle with a cloth. Then click on the button. The machine will dispense points of solderpaste in a matrix and another point right of the matrix (picture below shows the process and some parameters). 

![calibrate nozzle](https://user-images.githubusercontent.com/44228694/52587186-cbe05100-2e39-11e9-9767-02f6d7ae6ec6.png)

As you can see in the picture, the  flow develops through the nozzle. After that the camera detects the exact position of the last point of solderpaste. The values "Nozzle Offset X and Y" indicate the difference between the assumed position and the exact position. For the camera detection you need a good contrast betweeen solderpaste and the test PCB (the copper on the test PCB is a very good contrast to solderpaste and has the same height as the PCB height we used for our tests). For the camera detection you need some filters (you just have to configure it once):

![einstellungen kameraerkennung nozzle](https://user-images.githubusercontent.com/44228694/52663190-5bebcc80-2f06-11e9-8987-cd326e036c30.png)


Press "Add" to add a filter and "Copy Here" to save them. When you want to see which filters you have selected you press "To Display".

After that you can finally press "Measure XY".

The last calibration step is **"Measure PCB"**. When you click on the button, the camera finds the exact positions of the fiducials you defined in the .pos file of the PCB before (on tab "Run Job").

![fiducials](https://user-images.githubusercontent.com/44228694/52590066-af93e280-2e40-11e9-908e-a89c6c96b951.png)

Now you can use the machine to dispense solderpaste on your PCB pads.


## Step by step instructions for the dispensing process

The **first step** is to fill in the textboxes "Speed", "Value", "Retract" and "Offset". If you need an example you can use our values which are displayed in the "Overview".

* Speed: speed of the spindle
* Value: distance traveled by the spindle to dispense an amount of solderpaste (> 0,001 mm)
* Retract: distance traveled by the spindle to build up and reduce pressure (> 0,1 mm)
* Offset: distance between PCB and nozzle (> 0 mm)

**Second step**: Load .gbr file  with pad positions

**Third step** is the calibration described in "Dispense Setup". After mounting the solderpaste cartridge, move the piston down until the noozle starts to ooze. Then click RECTRACT to stop the flow. Its only needed once per mounting a cartridge. You maybe have to repeat the step "Measure XY" a few times until the flow is constant (vary dispense parameters if needed: more information in [Good to know](#Good-to-know)). 

**Fourth step**: Press "Dispense"

If you need to stop this process, you only have to press "Stop" (maybe a few times).


## Good to know

* You have to press ENTER when you type in a value to a textbox
* Jogging can be done with shortcuts or by pressing the buttons at the bottom right (with values ​​entered)
* Z-Calibration only needs to be done once if the PCB height stays the same
* copper is a very good contrast to solderpaste when the camera needs to detect it
* How to find optimal dispense parameters: 

when "Offset" is to high the solderpaste sticks to the nozzle and forms a thread, when it's to low the solderpaste is flattened

If "Value" is too small the points of solderpaste get to small or disappear and if "Value" is to big the points get too big.

"Speed" shouldn't be too high and a good value for "Retract" is 0,2 mm