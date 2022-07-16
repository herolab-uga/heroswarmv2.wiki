
# Frame 3D printing (You may skip this step if you have the frame already printed)
The HEROSwarm V2 frame is designed for 3D printing. The .stl files are available in this repository and the new PCB-based chassis will be open-sourced once it is completed. There are 5 unique parts that make up the Swarm chassis:

|Part                           |Quantity|
|-------------------------------|--------|
|[Motor Mount](https://github.com/herolab-uga/heroswarmv2/blob/main/models/HeroSwarm%20V2.2%20drv8835_Motors%20%2B%20H-Bridge%20v5.stl)                    |   1    |
|[Powerboost and SBC Mount](https://github.com/herolab-uga/heroswarmv2/blob/main/models/HeroSwarm%20V2.2%20drv8835_PiMount%20v4%20v8.stl)       |   2    |
|[Feather Sense Mount](https://github.com/herolab-uga/heroswarmv2/blob/main/models/Feather%20Mount%20Copy%20v1.stl)            |   1    |
|[Short Pillars](https://github.com/herolab-uga/heroswarmv2/blob/main/models/Short_Support%20v3.stl)                  |   4    |
|[Long Pillars](https://github.com/herolab-uga/heroswarmv2/blob/main/models/Long_Support%20v4.stl)                   |   4    |
|[Motor Cap](https://github.com/herolab-uga/heroswarmv2/blob/main/models/Motor%20Cap%20Updated%20v4.stl)| 2|

 
You should download the files and import them into a slicer depending on the printer you want to use. For single robots, the Creality printer in the lab will suffice, you will need can get the installer for the Creality Slicer [here](https://www.creality.com/pages/download-ender-3-v2?spm=..page_1934481.products_display_1.1). If multiple Swarmbots are being made contact the Fabrication Lab at Driftmier to use their printers.


## Steps for 3D printing
** Slicing the Parts
Import the parts to the Creality Slicer and arrange them so that they fit on the build plate, you might have to do multiple prints. A .15 mm layer height and 10% infill will suffice for these parts. Slice the parts to get the amount of time and filament needed to print the parts. Save the part to the SD Card in the 3D printer using a name you will remember.  

**Setting up the 3D printer**
If you are using the lab printer, the first step is to get the 3D printer ready. Check the filament spool to make sure there is enough to complete the print based on the estimate from the slicer, and apply glue to the bed to promote part adhesion. Insert the SD card with the slicer files, navigate the file system to find the Swarm Body files, and start printing. The printer will heat up and start printing. Watch the first layer to make sure the parts are printing correctly. When all the parts are printed remove the bed and wash it so that the glue build-up does affect future prints.   

<p align="center">
<img src=https://github.com/herolab-uga/heroswarmv2/blob/main/images/creality_slicer.png width="300" height = "300">
</p>