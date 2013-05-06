### Standard build

Get the SSR Source tarball and unpack it where ever you wish, then open a Terminal window and cd into the newly created folder.

You now have two options:

1) If you want to build local binaries - i.e. for local developing/testing - you can build and run the SSR Linux-style:

    ./configure JACK_LIBS="-L/usr/local/lib -ljack" JACK_CFLAGS=-I/usr/local/include/jack
    make