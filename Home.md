* H264 multicast RTP receiver : 

`gst-launch-0.10 -v udpsrc port=20000 multicast-group=232.4.5.6 caps="application/x-rtp" ! rtph264depay ! ffdec_h264 ! autovideosink`

* H264 RTSP receiver : 
`gst-launch-0.10 rtspsrc location=rtsp://192.168.0.14:8554/unicast ! decodebin ! ffmpegcolorspace ! autovideosink`