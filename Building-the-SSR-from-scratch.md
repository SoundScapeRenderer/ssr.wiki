### Standard build

Get the SSR Source tarball and unpack it where ever you wish, then open a Terminal window and cd into the newly created folder.

You now have two options:

1) If you want to build local binaries - i.e. for local developing/testing - you can build and run the SSR Linux-style:

    ./configure JACK_LIBS="-L/usr/local/lib -ljack" JACK_CFLAGS=-I/usr/local/include/jack
    make

And run the SSR using the start script that comes with it:

    ./data/ssr.sh

The binaries do not get wrapped in an .app bundle and nothing will be installed.
You can pass arguments to the SSR the same way you would do it on Linux, have a look at the Manual: https://dev.qu.tu-berlin.de/projects/ssr/files.

2) If you want to build a clickable .app bundle and wrap it into a .dmg image, you can build the SSR OSX-style:

 
   ./configure JACK_LIBS="-L/usr/local/lib -ljack" JACK_CFLAGS=-I/usr/local/include/jack --enable-app-bundle
make dmg    


You can also name the .dmg:


    ./configure JACK_LIBS="-L/usr/local/lib -ljack" JACK_CFLAGS=-I/usr/local/include/jack --enable-app-bundle="SoundScapeRenderer-0.3.1-MacOSX-10.6-64bit.dmg" 
make dmg


The resulting .dmg is output to the SSR source root folder. The .app bundle inside contains all non-system dynamic libraries needed by the SSR, except the Jack libs. So it should run on every OS X 10.6.x with Jack installed.

### Build with InterSense tracker support

Tested with IntertiaCube3, software version 4.17

Get the SDK from http://www.intersense.com/. It should contain a dynamic library called libisense.dylib and two header files called isense.h and types.h.

Put libisense.dylib into /usr/local/lib
Put InterSense header files into /usr/local/include/intersense

Then build like described above, but add CPPFLAGS=-I/usr/local/include/intersense to the configure parameters. So to build locally you would do: