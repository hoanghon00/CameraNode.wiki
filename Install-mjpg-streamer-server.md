To stream image via network, we need a streamer server for streaming purpose. In this section, we will install a mjpg-streamer server to serve our purpose.

Let's start. 
## Install packages and libraries
Firstly, if you run Raspbian or Debian, should update, upgrade and reboot system.
```
$ sudo apt-get update
$ sudo apt-get upgrade
```
Install SVN client to pull the source code of mjpg-streamer:
```
$ sudo apt-get install subversion
```
Then, install libraries that support for mjpg-streamer service:
```
$ sudo apt-get install libv4l-dev  libjpeg8-dev
```
Install package to support display, convert and edit the raster or vector image:
```
$ sudo apt-get install imagemagick
```
## Download and compile mjpg-streamer
Download source code of mjpg-streamer from SVN server.
```
$ cd ~
$ svn co https://svn.code.sf.net/p/mjpg-streamer/code/ 
```
Build the source code:
```
$ cd code/mjpg-streamer
$ make USE_LIBV4L2=true clean all
```
After a while, the compilation is completed, let's continue to install built mjpg-streamer:
```
$ sudo make DESTDIR=/usr install
```
## Test streamer service
```
$  mjpg_streamer -i "/usr/lib/input_uvc.so -d /dev/video0 -y -r 640x480 -f 10" -o "/usr/lib/output_http.so -p 8090 -w /var/www/mjpg_streamer"
```

Now, a mjpg-streamer server is running, just run the webpage **CameraNode-stream.html** in source code folder with IP Address modified to view stream video with your camera.