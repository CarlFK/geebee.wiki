<details>
<summary>
Summary: make a usb stick, use it to install Debian and Voctomix with configs. (click here for more stuff.)
</summary>

Note: This does not setup camera and microphone, which is surprising given that is the point of this project.  Adding camera and microphone is done in the next step: [[Adding Camera and Microphone]]

These instructions are for setting up a dedicated machine. This is advisable for production, but you can use your personal machine too.

The problem with using a personal machine is reliability.   Like any application, there is chance something you do will cause problems with other things.  You might delay an event "just a few more minutes while I downgrade a package."  or maybe you get a new laptop that does not have USB-A.  *shrug*  Use your good judgement. 
</details>


# Make an Installer 
(This is about the same as [DebConf Video usb](https://debconf-video-team.pages.debian.net/ansible/usb_install/usb_quick_start.html) and  [GeeBee Testing](Demo-setup-for-Testing) )

Figure out the dev/sdX of your usb thumb drive.  
```
sudo apt install curl git pmount syslinux-efi syslinux-common
git clone https://salsa.debian.org/carlfk-guest/ansible.git  
cd ansible/usbinst
./mk_usb_installer.sh /dev/sdX configs/geebee.cfg
```
You should see: `Please boot the target machine from the USB stick now.`  

# Install
You now have an installer on the usb stick that will:
 1. Install Debian (the d-i installer will prompt for target disk and password) 
 1. Install some of the DebConf Video team system 
 1. Install Voctomix V2 from the CCCs repo
 1. Install and enable a bunch of systemd scripts 


# Run
Once it is done and rebooted, you should get a desktop with some console windows showing:
 1. htop cpu usage 
 1. ls /srv/...video/... to verify video is being saved.
 1. disk usage
 1. ip r - the current IP address so you can ssh in, username: videoteam

videoteam-voctocore.service should start core, with video monitoring turned on so you see a window with the mix.

And the the layouts will change a whole bunch to make it obvious this is working: 

```
 # /etc/systemd/system/videoteam-voctocore-cmds.service
 PartOf=videoteam-voctocore.service
 ExecStart=/home/videoteam/voctomix-outcasts/voctocore-cmds.py -v --delay 2.5 -f /etc/voctomix/vocto.cmds
```
vocto.cmds will flip though a bunch of layouts for the fun of it.  Only the last one is needed, plus some streaming setup which isn't very visible. 

<img width="192" height="108" alt="image" src="https://github.com/user-attachments/assets/281c77c1-9225-4b0b-a566-1e8a9fd1152d" />

VoctoGui starts.  because it is handy for testing, but not for production use in the simple default case.  

Once you have confirmed the base install is working, do the next step: [[Adding Camera and Microphone]]