[Home](https://github.com/Canmi21/USBMETER-V1.5/wiki)

## PCB

1. **File Acquisition**
You can download the [Gerber files](https://github.com/Canmi21/USBMETER-V1.5/releases/tag/Gerber) and [EDA files](https://github.com/Canmi21/USBMETER-V1.5/releases/tag/EDA) for this project from my [GitHub repository](https://github.com/Canmi21/USBMETER-V1.5/releases).

2. **PCB Fabrication**
Any PCB manufacturer supports PCB fabrication using Gerber files. Please note the thickness and layers of the PCB. These details are specified in the description page of my [repository](https://github.com/Canmi21/USBMETER-V1.5/releases/tag/Gerber).

3. **PCB Differentiation**
The PCB section of this project is divided into two parts: the mainboard and the sandwich structure PCB. Both PCBs have different layer configurations and thicknesses. The color can be chosen arbitrarily without affecting the final result.

4. **Mainboard PCB**
The mainboard PCB can be fabricated with a thickness of 0.8-1.0mm. I recommend 0.8mm. In this case, I am using 1.0mm. For soldering, I recommend using SMT stencil to print solder paste corresponding to the shape and placing components according to the provided [iBOM](https://github.com/Canmi21/USBMETER-V1.5/releases/tag/iBOM) reference table. Please refer to the image below.   

![USBMETER-V1.5](https://raw.githubusercontent.com/Canmi21/USBMETER-V1.5/main/assets/MB-1.0mm.png)

![USBMETER-V1.5](https://raw.githubusercontent.com/Canmi21/USBMETER-V1.5/main/assets/SMT-Finish.png)

![USBMETER-V1.5](https://raw.githubusercontent.com/Canmi21/USBMETER-V1.5/main/assets/SMT-Final.png)

**Note:** Ensure to check for virtual soldering of the LGA pins of the main controller.

5. **Sandwich PCB**
The sandwich PCB provides [EDA](https://github.com/Canmi21/USBMETER-V1.5/releases/tag/USBMETER-V1.5) files and [Gerber files](https://github.com/Canmi21/USBMETER-V1.5/releases/tag/Gerber). If using the default Gerber files, they need to be separated into two pieces of border, and then soldered onto the mainboard after fitting the screen. Please refer to the image below.

![USBMETER-V1.5](https://raw.githubusercontent.com/Canmi21/USBMETER-V1.5/main/assets/PR-Diagram.png)

6. **Acrylic**
After completing the above steps, use a soldering iron to melt the solder wire to fix the screws, mainboard, and sandwich structure frame together, replacing the position of the M.2 screws. Then, use a temperature-controlled soldering iron to heat and solder the slotted bottom plate and the copper pillar of the mainboard together, recommended at 230°C. Finally, use UV adhesive to bond the screen and the top layer of acrylic. The bottom layer of acrylic can be bonded together using adhesives such as 502, 304. Please refer to the image below after completion.

![USBMETER-V1.5](https://raw.githubusercontent.com/Canmi21/USBMETER-V1.5/main/assets/EP-Diagram.png)

![USBMETER-V1.5](https://raw.githubusercontent.com/Canmi21/USBMETER-V1.5/main/assets/main.png)

![USBMETER-V1.5](https://raw.githubusercontent.com/Canmi21/USBMETER-V1.5/main/assets/BA-Finish.png)

**END-W-**   

Next [Usage Tutorial](https://github.com/Canmi21/USBMETER-V1.5/wiki/Usage-Tutorial)