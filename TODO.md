On screen:  
* disk usage 
* IP address 
* vu meter (other than vocto gui) (build into stream monitor?)

* hardware -> ingest config - currently it is defined in inventory (good) but I feel it could use some tweeking:
> `audio_source: "alsasrc device=hw:PCH`
> `audio_source: "alsasrc device=hw:W30`  
> `video_source: "v4l2src device=/dev/v4l/grabber`
> `video_source: "libcamerasrc`  
Im sure this one should use camera-name         : Select by name which camera to use.
