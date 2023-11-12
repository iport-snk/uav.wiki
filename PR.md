* https://www.tomshardware.com/how-to/use-raspberry-pi-camera-with-bullseye
* https://urpylka.com/posts/post-59/


`libcamera-vid -t 0 --inline --width 1920 --height 1080 --framerate 15 -o - | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8554/stream}' :demux=h264`


# install a missing dependency
`$ sudo apt-get install libx264-dev libjpeg-dev`
# install the remaining plugins
`$ sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev gstreamer1.0-plugins-ugly gstreamer1.0-tools  gstreamer1.0-gl gstreamer1.0-gtk3`