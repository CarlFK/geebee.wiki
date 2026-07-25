Summary: make a usb stick, use it to install Debian and Voctomix with configs.
# Make an Installer 
This is about the same as https://debconf-video-team.pages.debian.net/ansible/usb_install/usb_quick_start.html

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


***

The things that need attention:

# Systemd weirdness: 
```
videoteam@gbtest:~$ sudo systemctl restart videoteam-voctocore
```
works: core restarts, cmds sends commands, you see the layout change a bunch of times.

```
videoteam@gbtest:~$ sudo systemctl stop videoteam-voctocore
videoteam@gbtest:~$ sudo systemctl start videoteam-voctocore
```
****Fail****: core stops, starts, you see the default layout and it ****doesn't change****. 

Issue:  https://github.com/CarlFK/geebee/issues/6


# voctogui KeyError pip:

Issue: https://github.com/voc/voctomix/issues/393

 * `sudo systemctl status videoteam-voctogui.service --no-pager -l`
 * see:
 * `Jun 03 18:11:28 gbtest voctogui.py[1915]:     INFO BlinderToolbarController: on_stream_status callback w/ status live >
 * Click "Cut" 
 * `sudo systemctl status videoteam-voctogui.service --no-pager -l`
 * see:
```
Jun 03 18:20:11 gbtest voctogui.py[1915]:     INFO PreviewToolbarController: Changing new composite to 'fs(cam,slides)'
Jun 03 18:20:11 gbtest voctogui.py[1915]: Traceback (most recent call last):
Jun 03 18:20:11 gbtest voctogui.py[1915]:   File "/opt/voctomix2/release/voctogui/lib/toolbar/mix.py", line 50, in on_btn_clicked
Jun 03 18:20:11 gbtest voctogui.py[1915]:     self.preview_controller.set_command(output,False)
Jun 03 18:20:11 gbtest voctogui.py[1915]:     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
Jun 03 18:20:11 gbtest voctogui.py[1915]:   File "/opt/voctomix2/release/voctogui/lib/toolbar/preview.py", line 160, in set_command
Jun 03 18:20:11 gbtest voctogui.py[1915]:     self.composites[command.composite]['button'].set_active(True)
Jun 03 18:20:11 gbtest voctogui.py[1915]:     ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^
Jun 03 18:20:11 gbtest voctogui.py[1915]: KeyError: 'pip'
```

 * `sudo systemctl disable videoteam-voctocore-cmds.service`
 * `sudo reboot`
 * Click Cut, no error.  (gui changes from cam (ball) to slides (vivid color bars).

* voctocore-cmds:
* ExecStart=/home/videoteam/voctomix-outcasts/voctocore-cmds.py -vvv --delay 2.5 \
  -f /etc/voctomix/vocto.cmds --wait-for-core

* https://github.com/CarlFK/voctomix-outcasts/blob/master/voctocore-cmds.py
* https://veyepar.nextdayvideo.com/temp/geebee/blue/etc/voctomix/vocto.cmds

The above reproduces the error with my automated setup, minimal human touching.

This also demos it:
* Using the core and gui ini files: https://veyepar.nextdayvideo.com/temp/geebee/blue/etc/voctomix/
* start core, start gui
```
videoteam@gbtest:~$ telnet localhost 9999
Trying ::1...
Connected to localhost.
Escape character is '^]'.
transition pip(cam,slides)
composite pip(cam,slides)
```
* gui and core monitor change to pip. 
* im gui, click Cut.  no change, same gui error.




