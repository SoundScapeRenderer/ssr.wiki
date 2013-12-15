TODO: description of the different ways to use the SSR on OSX:

[[Application Bundle|Installing-on-Mac-OS-X#application-bundle]]

[[Building from Source|Installing-on-Mac-OS-X#building-from-source]]

## Application Bundle

This assumes you are using the precompiled SSR application bundle for Mac OS X. If you want to build the SSR yourself, have a look at [[Building from Source|Installing-on-Mac-OS-X#building-from-source]].

You can download the application bundle from http://spatialaudio.net/ssr.

The installation should be straightforward. Just double-click on the `.dmg` file and drag the `SoundScapeRenderer-x.x.x` folder to your `Applications` folder. Done.

The application bundle can be placed anywhere, but spaces in path names might cause trouble, so it's better to avoid them. Another thing is that Mac OS X sort of adds applications placed in the `/Applications` folder to the environment, so lets assume you put the SSR there (This also works for `$HOME/Applications`).

You'll also need the *JACK Audio Connection Kit* (JACK), be sure to get the 64-bit version from http://jackosx.com/.

## Building from Source

The following is an overview of instructions on how and what to set up in building the SSR for Mac OS X. Currently building is supported on Mac OS X Snow Leopard (10.6.x) and it's tested with 10.6.6 and 10.6.7.

### What to install first ?

#### XCode

Tested with version 3.2.6.

Can be downloaded from http://developer.apple.com/, but you have to register as a developer first. Maybe it's easier to install an older XCode from Mac OS X install DVD (there is something called "Optional Installs") and run an update afterwards.

#### MacPorts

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

* `pkgconfig`
* `libsndfile`
* `libsamplerate`
* `fftw-3-single`
* `qt4-mac`
* `boost`
* `libxml2`

Ports are installed using

    sudo port install <portname>

Because ports are compiled locally, it may take several hours to install all ports. Issuing one command to install all ports might be more convenient:

    sudo sh -c "port install pkgconfig && port install libsndfile && port install libsamplerate && port install fftw-3-single && port install qt4-mac && port install boost && port install libxml2"

As an alternative to MacPorts, it *may* also work with [[Homebrew|http://mxcl.github.io/homebrew/]] but we didn't try. If you did, tell us!

#### Ecasound

Tested with version 2.7.2

Download from http://www.eca.cx/ecasound/

It didn't work with 2.9.0 for us, older versions can be found there: http://ecasound.seul.org/download/.

In Terminal go into the unpacked ecasound folder and do:

    ./configure CPPFLAGS=-I/opt/local/include LIBS=-L/opt/local/lib

When the `configure` script is finished, check if *libsndfile* and *libsamplerate* are enabled.
It should look something like that:

    ...
    -----------------------------------------------------------------
    Following features were selected:
    ...
    Libsndfile:             yes
    ...
    JACK support:           yes
    Libsamplerate support   yes
    ...
    -----------------------------------------------------------------
    ...

If not, check that all MacPort packages mentioned above are installed.
If everything looks OK, continue with:

    make
    make install

For the last step you need write access to `/usr/local`. If it doesn't work, use this instead:

    sudo make install

##### Ecasound -- git version

*Note:* if you successfully installed Ecasound 2.7.2, you *don't* need this!

If you want to use the newest Ecasound version from their git repository (http://ecasound.seul.org/ecasound.git) with OS X 10.9 (Mavericks), you can try this:

    ./configure CXX="clang++ -stdlib=libc++" CPPFLAGS=-D_DARWIN_C_SOURCE

Note, however, that you will have to use the same `-stdlib` options when configuring the SSR.

#### JackOSX

Tested with version 0.87 (64 bit) which includes:

* Jackdmp 1.9.6
* JackRouter 0.9.3
* JackPilot 1.7.0

Download at http://www.jackosx.com/ and be sure to get the 64 bit version.

### Standard build

Get the SSR Source tarball and unpack it where ever you wish, then open a Terminal window and `cd` into the newly created folder.

First of all, you have to issue this command in order for `pkg-config`to find the installed JACK version:

    export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig

You now have two options:

1) If you want to build a clickable application bundle and wrap it into a `.dmg` image, you can build the SSR in the *Mac OS X* style:

    ./configure --enable-app-bundle
    make
    make dmg

You can also name the `.dmg`:

    ./configure --enable-app-bundle="SoundScapeRenderer-0.3.1-MacOSX-10.6-64bit.dmg"
    make
    make dmg

The resulting `.dmg` is output to the SSR source folder. The application bundle inside contains all non-system dynamic libraries needed by the SSR, except the JACK libs. So it should run on every Mac OS X 10.6.x with JACK installed.

2) If you want to build and install in the *Linux* style:

    ./configure
    make
    make install

For the last step you need write access in `/usr/local`. If it doesn't work, use this instead:

    sudo make install

The binaries do not get wrapped in an application bundle but they will be installed in `/usr/local/bin` and some files will be installed in `/usr/local/share/ssr`.
If you want to remove all these file again, just do:

    make uninstall

or (if you used `sudo`before):

    sudo make uninstall

You can start the SSR and pass arguments to the SSR the same way you would do it on Linux.

### Build with InterSense tracker support

Tested with IntertiaCube3, software version 4.17

Get the SDK from http://www.intersense.com/. It should contain a dynamic library called `libisense.dylib` and two header files called `isense.h` and `types.h`, respectively.

Put `libisense.dylib` into `/usr/local/lib` and the header files into `/usr/local/include/intersense`.

Then build like described above, but add `CPPFLAGS=-I/usr/local/include/intersense` to the configure parameters:

    export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
    ./configure CPPFLAGS=-I/usr/local/include/intersense

For some strange reason the full path of `libisense.dylib` is not written to the header of the binary. So if you configure with `--enable-app-bundle` and then do `make dmg` to build an application bundle, a tool called `dylibbundler` will ask you to enter its path (`/usr/local/lib`) several times.
