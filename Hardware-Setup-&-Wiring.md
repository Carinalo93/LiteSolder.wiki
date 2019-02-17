--> [LiteSolder Parts](LiteSolder-Parts)

--> [Outsourced Parts](Outsourced-Parts)

**Description**

The following text gives an advice to assemble the LiteSolder. The housing of the mechanical switch and futhere parts are printed with a Prusa 3D printer. The CAD file is provided [here](https://github.com/Carinalo93/LiteSolder/tree/master/Logo). For the wiring inside we created a PCB which fits exactly in the housing. You can find the eagle file [here](https://github.com/Carinalo93/LiteSolder/blob/master/Logo/Testplatine_2018-10-17.zip). Instead of using a PCB you can also wire ist yourself with braids.

You will need to print the parts in from the LiteSolder Parts-Link and the Outsourced buyable parts. The [video](https://github.com/Carinalo93/LiteSolder/blob/master/Logo/Storyboard1.wmv) shows how the assembly works. 

**Step 1: Disassembly**

Disassemble the A-Axis stepper motor and get rid of the groundplate which is holding the A-Axis and the stepper. Now disassemble the A-Axis endstop. Be careful with the screws, we will need them later.

**Step 2: Assembly of the plates**

Now we can assemble the new upper plate and the new groundplate we have created to hold the extruder unit. To fix the upper plate use four M4 Screws and T-Nut-Bricks. Than we can reassemble the A-Axis stepper and the endstop . The unit should look like the picture below.

![view1](https://user-images.githubusercontent.com/25740406/52914904-10eb0400-32ce-11e9-879c-172a7d843f37.png)


**Step 3: Mounting the extruder**

Were ready to mount the extruder unit at the modified plates. Fix with four screws the upper extruder unit and plug the extruder stepper motor in the upper extruder unit. After it we can fix the motor and lower extruder unit. Take four M2,5x50 screws to complete the extruder. At last we need to plug the guiderail brick in to the guide rail. You will need some force to plug it in. After it connect the guiderail blick with the spindel using two M4 screws.

YAY!

![view2](https://user-images.githubusercontent.com/25740406/52914905-10eb0400-32ce-11e9-8dae-44ca79a4eacb.png)


**Step 4: Electrical Wiring**

Lets assemble the switch for selecting the actual axis. We have created an pcb for to connect the switch and the terminals. But you could also solder the terminals to the switch. Fix the LiteSolder Switch and cut the wires from the A-axis and connect the A-Axis and Extruder-Stepperwires to the switch. Be careful with right poles for each phase.


![img_0272](https://user-images.githubusercontent.com/44228694/52430895-67568680-2b07-11e9-9bde-620391de156c.JPG)

![mechswitchpcb](https://user-images.githubusercontent.com/44228694/52430897-69204a00-2b07-11e9-8a30-cbc1aadfa679.JPG)

Were ready!

**Step 5: Mount the solderpaste**
Now configure the axis in our LiteSolder Software. Test your parameters before mounting the solderpaste cartridge. 
This completes the setup! 👍 

![view3](https://user-images.githubusercontent.com/25740406/52914906-10eb0400-32ce-11e9-9fdd-5a515c50861e.png)




