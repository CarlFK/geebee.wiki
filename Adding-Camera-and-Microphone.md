warning: this page is very new.  No one has tried to follow these instructions yet.  I will remove this text when someone is successful.

Starting with the system created with the [[Install]] process, we need to change the virtual AV devices to something real: a camera, microphone and HDMI grabber.

The quick way is to edit '/etc/voctomix/voctocore.ini' and change the 2 sets of video_source and audio_source lines.

If you are setting up the Dell 7212 tablet with a Warrky HDMI capture device:

```
[source.cam]
video_source=libcamerasrc ! videoscale ! videoconvert
audio_source=alsasrc device=hw:PCH provide-clock=false slave-method=re-timestamp

video_source=v4l2src device=/dev/v4l/grabber ! video/x-raw,format=YUY2,width=1280,height=720 ! videoconvert ! videorate
audio_source=alsasrc device=hw:W30 provide-clock=false slave-method=re-timestamp
```

It is quick, but it won't work because /dev/v4l/grabber isn't a thing (yet.)

The quick way to solve this is to use /dev/video6  Which is probably correct but not reliable.  

The proper way to fix is leave /dev/v4l/grabber and install this udev rule:

```
/etc/udev/rules.d/71-grabber.rules 
SUBSYSTEM=="video4linux", \
 ATTRS{idVendor}=="345f", ATTRS{idProduct}=="2131", \
 ATTR{index}=="0", \
 SYMLINK+="v4l/grabber", \
 TAG+="systemd"
```

