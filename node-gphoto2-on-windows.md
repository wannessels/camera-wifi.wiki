installeer [node.js 0.10](http://nodejs.org/dist/v0.10.38/)

# node-gphoto2
[node-gphoto2](https://github.com/lwille/node-gphoto2) should already work on linux/mac

[my fork](https://github.com/wannessels/node-gphoto2) (work in progress) will try to get it running on windows
currently trying to figure out how to properly reference to libgphoto2

gyp is used to link to native code, defined in [binding.gyp](https://github.com/wannessels/node-gphoto2/blob/master/binding.gyp)
Can't figure out how to link to gphoto2 dlls yet

### how to build gphoto2 on windows.
from [this guide](https://landingfield.wordpress.com/2013/03/03/compilation-of-libgphoto2-under-cygwin/)

download [sources](http://sourceforge.net/projects/gphoto/files/latest/download?source=files)

install cygwin with these packages (binaries + sources)
* autoconf
* libtool
* pkg-config
* GNU make
* libusb
* gcc-core
* gcc-g++
* libiconv
* gettext

/cygdrive/c/projects/camera-wifi/libgphoto2-2.5.7
```
./configure
make
make install
```

/cygdrive/c/project/camera-wifi/node-gphoto2
```
npm install --msvs-version=2013
```


