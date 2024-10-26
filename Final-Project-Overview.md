# Overview
For my final project, I will implement a web server for SEN55 all-in-one environmental sensor by Sensirion on the Avnet MiniZed using the Petalinux tools.

![final-project-block-diagram](https://github.com/user-attachments/assets/85ebe8b1-8180-4e69-ae91-1d96cf299557)

# Target Build System
I plan to use the [AMD/Xilinx Petalinux tools](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/embedded-software/petalinux-sdk.html) which uses **Yocto** as its base build system. Petalinux is a combination of Yocto with the addition of AMD/Xilinx meta layers and extra tools such as XSCT, XSDB, etc.

The Petalinux documentation page is [here](https://docs.amd.com/r/en-US/ug1144-petalinux-tools-reference-guide/Overview). 

AMD/Xilinx specific Yocto information can be found [here](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841883/Yocto).

# Hardware Platform
I will be using the [Avnet MiniZed](https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/minized/) as my target hardware platform. It is an AMD/Xilinx Zynq 7Z007S development board. The Zynq 7Z007S device is a FPGA SoC that features a single core ARM Cortex A9 MPCore.

Related documentation for the Avnet Minized can be found [here](https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/minized/).

The sensor that I will be using is [SEN55 by Sensirion](https://sensirion.com/products/catalog/SEN55). It is an all-in-one solution for measuring air quality parameters such as NOx, VOC, particulate matter, humidity, and temperature. 

To simplify the sensor integration to the target hardware platform, I will be using the Grove-SEN55 by Seeed Studio. The product page and documentation can be found [here](https://www.seeedstudio.com/Grove-All-in-one-Environmental-Sensor-SEN55-p-5373.html).

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.