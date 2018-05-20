OS:  Kubuntu 18.04
hardware:
* install cheese to get webcam working with zoom

power configurations:
* open systems settings -> powermanagement
    *Under energy savings make the following change for each tab (On AC, On Battery, On Low Battery)
         *Scroll Down to Button Events Handling: Set When Laptop Lid Closed to Suspend
    *Under activity settings scroll down to Button Events Handling: Set When Laptop Lid Closed to Suspend
* With sudo modify /etc/systemd/logind.conf
    * un-comment :HandleSuspendKey=suspend,HandleLidSwitch=suspend,HandleLidSwitchDocked=suspend 


Global hotkeys Customizations:
* Change Desktop Left : ctrl+shift+left
* Change Desktop Right: ctrl+shift+right
* Change Desktop of selected window left : command+shift+left   --- command will show up as meta
* Change Desktop of selected window right : command+shift+right
* Open Terminal window : ctrl+alt+t

Software:
* install chrome
* install vim
* install curl
* install openvpn
* setup vpnunlimited to work with openvpn
* write bash script for turning on/off vpn
   *configure symbolic link to turn on vpnconnect
   *configure symbolic link to turn off vpndisconnect
* install git
* install pathogen
* install nerdTREE

