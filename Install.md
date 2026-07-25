Summary: make a usb stick, use it to install Debian and Voctomix with configs.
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
 1. Not install [SideDoor](https://github.com/CarlFK/geebee/tree/main/ansible/roles/sidedoor), so no ssh tunnel.   See [ansible-firstboot.sh](https://veyepar.nextdayvideo.com/scripts/ansible-firstboot.sh) `ansible-playbook ... --skip-tags sidedoor`

# Boot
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