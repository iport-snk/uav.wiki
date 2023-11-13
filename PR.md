### reading list
* https://www.tomshardware.com/how-to/use-raspberry-pi-camera-with-bullseye
* https://urpylka.com/posts/post-59/

### [RTSP streaming from Raspberry PI](https://gist.github.com/osirisinferi/ed24a0d6fb6d25c16e4cb9d90834b4e0#rtsp-streaming-from-raspberry-pi)
### [libcamera-install](https://github.com/waveshare/libcamera-install/blob/main/README.md)

### prerequisites
1. `$ sudo apt-get install libx264-dev libjpeg-dev`
1. `$ sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev gstreamer1.0-plugins-ugly gstreamer1.0-tools  gstreamer1.0-gl gstreamer1.0-gtk3`



### Streaming examples
* `libcamera-vid -t 0 --inline --width 1920 --height 1080 --framerate 15 -o - | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8554/stream}' :demux=h264`
* `# libcamera-vid -t 0 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=1 pt=35 ! udpsink sync=false host=127.0.0.1 port=5600`
* `# gst-launch-1.0 v4l2src device=/dev/video0 ! 'video/x-raw-yuv,width=640,height=480' !  x264enc pass=qual quantizer=20 tune=zerolatency ! rtph264pay ! udpsink host=127.0.0.1 port=1234`

### [mediamtx](https://github.com/bluenviron/mediamtx#rtsp-cameras-and-servers)
`# docker run --rm -it --network=host --privileged --tmpfs /dev/shm:exec -v /run/udev:/run/udev:ro -e MTX_PATHS_CAM_SOURCE=rpiCamera bluenviron/mediamtx:latest-rpi`

run vlc 

`vlc --network-caching=50 --rtsp-tcp rtsp://192.168.1.224:8554/cam`

