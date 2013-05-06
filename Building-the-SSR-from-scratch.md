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

     ./configure JACK_LIBS="-L/usr/local/lib -ljack" JACK_CFLAGS=-I/usr/local/include/jack --enable-app-  bundle
     make dmg


You can also name the .dmg:


    ./configure JACK_LIBS="-L/usr/local/lib -ljack" JACK_CFLAGS=-I/usr/local/include/jack --enable-app-bundle="SoundScapeRenderer-0.3.1-MacOSX-10.6-64bit.dmg" 
make dmg