# Overview
For my final project, I will implement a web server for SEN55 all-in-one environmental sensor by Sensirion on the Avnet MiniZed using the Petalinux tools.

![final-project-block-diagram](https://github.com/user-attachments/assets/85ebe8b1-8180-4e69-ae91-1d96cf299557)

# Target Build System
I plan to use a **Yocto** based build system which is integrated to the [AMD/Xilinx Petalinux tools](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/embedded-software/petalinux-sdk.html). Petalinux is a combination of Yocto with the addition of AMD/Xilinx meta layers and extra tools such as XSCT, XSDB, etc.

The Petalinux documentation page is [here](https://docs.amd.com/r/en-US/ug1144-petalinux-tools-reference-guide/Overview). 

AMD/Xilinx specific Yocto information can be found [here](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841883/Yocto).

# Hardware Platform
I will be using the [Avnet MiniZed](https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/minized/) as my target hardware platform. It is an AMD/Xilinx Zynq 7Z007S development board. The Zynq 7Z007S device is a FPGA SoC that features a single core ARM Cortex A9 MPCore which is fully supported by the Petalinux tools. The Petalinux image can be built for the Zynq 7Z007S device by generating a custom hardware platform. For this project, I will be using the hardware platforme generated using the minized_sensor_fusion project created using the reference projects mentioned [below](https://github.com/cu-ecen-aeld/final-project-jersonvm/wiki/Final-Project-Overview#open-source-projects-used). 

Related documentation for the Avnet Minized can be found [here](https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/minized/).

The sensor that I will be using is [SEN55 by Sensirion](https://sensirion.com/products/catalog/SEN55). It is an all-in-one solution for measuring air quality parameters such as NOx, VOC, particulate matter, humidity, and temperature. 

To simplify the sensor integration to the target hardware platform, I will be using the Grove-SEN55 by Seeed Studio. The product page and documentation can be found [here](https://www.seeedstudio.com/Grove-All-in-one-Environmental-Sensor-SEN55-p-5373.html).

I will source all the hardware components needed in this project.

# Open Source Projects Used
I will be using the [Sensirion Embedded I2C SEN5x Driver](https://github.com/Sensirion/embedded-i2c-sen5x) as part of my project.

I will also be using the following Avnet repositories to support the process of building the hardware platform and the Linux image for the Avnet MiniZed board.
* [https://github.com/Avnet/bdf](https://github.com/Avnet/bdf)
* [https://github.com/Avnet/hdl](https://github.com/Avnet/hdl)
* [https://github.com/Avnet/petalinux](https://github.com/Avnet/petalinux)

# Previously Discussed Content
I plan to use the lectures about Linux System Programming (threads, GCC, etc), Device Driver Development (customization, installation, etc), System Topics (networking), and Yocto build system (recipes, configuration, etc) for this project. 

# New Content
For this project assignment, the new content that is not tackled in the lectures includes the I2C communication protocol and external hardware (sensor) integration. 

# Shared Material
None.

# Source Code Organization
The Linux build repository will be hosted at [https://github.com/jersonvm/SEN55-Web-Server-on-Avnet-MiniZed](https://github.com/jersonvm/SEN55-Web-Server-on-Avnet-MiniZed).

The application code repository will be hosted at [https://github.com/jersonvm/SEN55-Web-Server-on-Avnet-MiniZed](https://github.com/jersonvm/SEN55-Web-Server-on-Avnet-MiniZed).

# Team Project Member
jersonvm

# Schedule Page
[https://github.com/cu-ecen-aeld/final-project-jersonvm/wiki/Final-Project-Schedule](https://github.com/cu-ecen-aeld/final-project-jersonvm/wiki/Final-Project-Schedule)