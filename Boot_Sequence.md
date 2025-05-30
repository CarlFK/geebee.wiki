Manage and configure the voctomix live editing software.

Boot:
* voctocore
* local-monitor - show the mix on the local display 
* voctocore-cmds.py - set core to PnP - this isn't happening :(
* videoteam-record-timestamp-ts/mp4 - start saving whatever to disk. - Was happening, now it isn't.
* cutlist.service - if something tells core to cut, log it.

As hardware is detected/available:
hardware:
  usb mic + camera 
  usb frame grabber: hdmi video + hdmi audio

ingest.py (s)
each ingest is a pair of A/V, probably should not launch until both up?

Hmm... camera can be static, like on orangePi /dev/v4l/by-path/platform-rkisp1-vir1-video-index0
OrangePi /etc/udev/rules.d/88-rockchip-camera.rules
ACTION=="add", SUBSYSTEM=="video4linux", ENV{ID_V4L_PRODUCT}=="*_mainpath", SYMLINK+="video-camera0"
so ...  later.


grabber is usb video and audio. audio alsa name: device=hw:W30

When graphics is available:
`WantedBy=graphical.target`
sink-display.sh - show the mixed streams.  or black if they have not started.

