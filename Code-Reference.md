Welcome to the code reference for the LiteSolder source code! Here you can find the most important functions that we added to the program and a list with the actual issues. 

To save and load values, we used implemented functions of the Liteplacer program. 

When you type in a new value in a textbox and press ENTER, the programm will send it directly to the TinyG and saves it.

## Actual Issues

* Residence time of the nozzle above the pad can be adjusted in the source code --> adjustment in the GUI
* implementing pathfinding algorithm for rectangular shaped pads
* supports further information from the RS-274X --> improvement of the gbr. file import
* implementing a reset for the measurement valid checkbox ("Run Job" tab) in the function called by the "Measure PCB" button ("LiteSolder" tab). 

## Functions

### private void m4place_radioButton_Click(object sender, EventArgs e)
### private void m4dispense_radioButton_Click(object sender, EventArgs e)

These are the functions which are called to switch the mode by clicking on it in the GUI. The values from the motor setup (textboxes on tab "LiteSolder") will be send to the TinyG.

### private void LoadGBR_Pos()

When this function is called, you can load a .gbr file and the program creates a list with the pad positions.

### private bool DoSolderpasteDispense(List<PcbPad> PadsOnPcB, double NozToCamX, double NozToCamY)

This function is called for the dispensing process. It uses the created list with the pad positions and the x- and y-distance from the camera to the nozzle. The coordinates in the list have to be in machine coordinates (available after clicking on "Measure PCB" which calls the next function).

### private bool BuildMachineCoordinateDataDispense_m()

Transfers the coordinates in machine coordinates.

### private void MeasureDispenseNozzleXY()

This function starts a small dispensing process for the calibration of the exact nozzle position with the camera.

### private void Z_calibration_button_Click(object sender, EventArgs e)

This function calibrates the height: z-position when the nozzle is down on the PCB

