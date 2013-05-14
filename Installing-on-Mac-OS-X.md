This assumes you are using the precompiled SSR Application Bundle for Mac OS X. If you want to build the SSR yourself, have a look at this [[section|Compiling-from-the-Git-repository#building-for-mac-os-x]].

### Application Bundle

For now, there is only the old version (0.3.4) available:
https://dev.qu.tu-berlin.de/attachments/download/1287/SoundScapeRenderer-0.3.4-MacOSX-10.6-10.7-64bit.dmg

### Installation

The installation should be straightforward. Just double-click on the `.dmg` file and drag the `SoundScapeRenderer-x.x.x` folder to your Applications folder. Done.

The application bundle can be placed anywhere, but spaces in path names might cause trouble, so it's better to avoid them. Another thing is that Mac OS X sort of adds applications placed in the `/Applications` folder to the environment, so lets assume you put the SSR there.

You'll also need JACK (http://jackosx.com/, be sure to get the 64 bit version).

### JACK Issues

If you are using the freely available JACK from http://jackosx.com/, you may encounter problems when saving the preferences for the first time.
You may get a pop-up error message telling you that JACK could not be started. 
This can be dealt with by logging on to your system as an administrator and saving the preferences there. From that on, the JACK can be started successfully from any user account.

### Building from Source

The following is an overview of instructions on how and what to set up in building the SSR for Mac OS X. Currently building is supported on Mac OS X Snow Leopard (10.6.x) and it's tested with 10.6.6 and 10.6.7.

#### What to install first ?

##### XCode

Tested with version 3.2.6.

Can be downloaded from http://developer.apple.com/, but you have to register as a developer first. Maybe it's easier to install an older XCode from Mac OS X install DVD (there is something called "Optional Installs") and run an update afterwards.

##### MacPorts

Tested with version 1.9.2

Download here: http://www.macports.org/

Then open a terminal and do an initial ports tree update

    sudo port selfupdate

If that is not working it's most likely because the router won't let you use rsync. So we switch to http:

    sudo nano /opt/local/etc/macports/sources.conf

Comment out the rsync entry

    #rsync://rsync.macports.org/release/ports/ [default]

And add a line

    http://www.macports.org/files/ports.tar.gz [default]

Now save the file and try the selfupdate again.

##### MacPorts ports

These ports have to be installed (dependencies are installed automatically)

* pkgconfig
* libsndfile
* fftw-3-single
* qt4-mac
* boost
* libxml2

Ports are installed using

    sudo port install <portname>

Because ports are compiled locally, it may take several hours to install all ports. Issuing one command to install all ports might be more convenient:

    sudo sh -c "port install autoconf && port install automake && port install pkgconfig && port install     libsndfile && port install fftw-3-single && port install qt4-mac && port install boost && port install libxml2"

##### Ecasound

Tested with version 2.7.2

Download from http://www.eca.cx/ecasound/

In Terminal go into the unpacked ecasound folder and do:

    ./configure
    make
    make install

For the last step you need write access to `/usr/local`. If it doesn't work, use this instead:

    sudo make install

##### JackOSX

Tested with version 0.87 (64 bit) which includes:

* Jackdmp 1.9.6
* JackRouter 0.9.3
* JackPilot 1.7.0

Download at http://www.jackosx.com/ and be sure to get the 64 bit version.

#### Standard build

Get the SSR Source tarball and unpack it where ever you wish, then open a Terminal window and `cd` into the newly created folder.

First of all, you have to issue this command in order for `pkg-config`to find the installed JACK version:

    export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig

You now have two options:

1) If you want to build a clickable application bundle and wrap it into a `.dmg` image, you can build the SSR in the *Mac OS X* style:

    ./configure --enable-app-bundle
    make dmg

You can also name the `.dmg`:

    ./configure --enable-app-bundle="SoundScapeRenderer-0.3.1-MacOSX-10.6-64bit.dmg" 
    make dmg

The resulting `.dmg` is output to the SSR source folder. The application bundle inside contains all non-system dynamic libraries needed by the SSR, except the JACK libs. So it should run on every Mac OS X 10.6.x with JACK installed.

2) If you want to build and install in the *Linux* style:

    ./configure
    make
    make install

For the last step you need write access in `/usr/local`. If it doesn't work, use this instead:

    sudo make install

The binaries do not get wrapped in an Application bundle but they will be installed in `/usr/local/bin` and some files will be installed in `/usr/local/share/ssr`.
If you want to remove all these file again, just do:

    make uninstall

or (if you used `sudo`before):

    sudo make uninstall

You can start the SSR and pass arguments to the SSR the same way you would do it on Linux, have a look at the Manual: https://dev.qu.tu-berlin.de/projects/ssr/files.

#### Build with InterSense tracker support

Tested with IntertiaCube3, software version 4.17

Get the SDK from http://www.intersense.com/. It should contain a dynamic library called libisense.dylib and two header files called isense.h and types.h.

Put libisense.dylib into `/usr/local/lib`
Put InterSense header files into `/usr/local/include/intersense`

Then build like described [[above|Compiling-from-the-Git-repository#building-for-mac-os-x]], but add `CPPFLAGS=-I/usr/local/include/intersense` to the configure parameters. So to build locally you would do:


    ./configure JACK_LIBS="-L/usr/local/lib -ljack" JACK_CFLAGS=-I/usr/local/include/jack CPPFLAGS=-I/usr/local/include/intersense make

For some strange reason the full path of libisense.dylib is not written to the header of the binary. So if you configure with --enable-app-bundle and then do make dmg to build an .app bundle, a tool called dylibbundler will ask you to enter its path (/usr/local/lib) several times.
