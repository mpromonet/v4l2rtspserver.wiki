* H264 multicast receiver : 

`gst-launch-0.10 -v udpsrc port=20000 multicast-group=232.4.5.6 caps="application/x-rtp" ! rtph264depay ! ffdec_h264 ! autovideosink`
