# Welcome to the bspwm-config wiki!

I will tell how i installed the necessary packages for my config for Void Linux. 

First, after installing Void Linux, you need to update the **_XBPS_** package manager:
`$ xbps-install -u xbps`

After updating the package manager, let's update all installed packages to the latest version:
`$ xbps-install -Syu`

After updating all installed packages to the latest version, let's install the **_Xorg_** graphical server and the **_xinit_** package which starts the Window System server and runs the graphical user environment or window manager:
`$ xbps-install xorg xinit`

After this we will install _**bspwm**_ and _**sxhkd**_. _**bspwm**_ is the window manager we'll be using, and _**sxhkd**_ is a software module that provides hotkey management in the X Window System:
`$ xbps-install bspwm sxhkd`

After this, we create a _**~/.config**_ directory where all the configuration files for our system will be stored:
'mkdir ~/.config'
