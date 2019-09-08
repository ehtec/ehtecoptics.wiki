# ehtecoptics Wiki

ehtecoptics is a FreeCAD 0.18+ plugin developed by Elias Hohl Technologies. It is providing a Workbench for the full simulation of optical designs including laser light sources, refractive materials, lenses, mirrors and absorbing materials.

## Installation

Firstly, you need to install FreeCAD 0.18 or newer. You can either download it from the website or with your package manager if you are using linux. Using Debian/Ubuntu, for example:

`sudo apt install freecad`

ehtecoptics requires numpy to work. You can install it with the package manager, for example

`sudo apt install python-numpy`

or using pip:

`python3 -m pip install numpy`

If you have never used FreeCAD before on this computer, start it now, check if there are any errors and close it again. This step is mandatory because it creates the .FreeCAD folder in your home directory.

Open a Terminal and enter the .FreeCAD directory:

`cd ~/.FreeCAD`

Type

`ls`

to check if there is a 'Mod' folder. If not, create it:

`mkdir Mod`

Enter it:

`cd Mod`

Make sure the git command is installed. If you are using Debian/Ubuntu, it can be easily done via

`sudo apt install git`

Clone the ehtecoptics repository:

`git clone https://github.com/ehtec/ehtecoptics`

Done! You can test your installation by typing

`freecad`

in the terminal or by starting FreeCAD from the menu. If you use the terminal, a message will appear that you are using the ehtecoptics extension.

Open the drop down menu for the workbench selection, and if you did everything correctly, an entry for ehtecoptics will be there! Select our newly installed workbench to use the ehtecoptics features.