Welcome to the SSR wiki!

The SoundScape Renderer (SSR) is a tool for real-time spatial audio reproduction providing a variety of rendering algorithms. It is available for GNU/Linux and MacOSX 10.6/10.7 and maybe it works on other UNIXes as well.

1. [[Installation]]

  1. [GNU/Linux](https://github.com/SoundScapeRenderer/ssr/wiki/Installation/#gnu/)
  1. [Mac OS X](https://github.com/SoundScapeRenderer/ssr/wiki/Installation##mac)
  1. [Others](#others)
      

1. [[Compiling from the Git repository]]

1. [[Configuration Files]]

1. [[SSR for MacOSX]]


# Installation Instructions for the SoundScape Renderer                                         

The SoundScape Renderer (SSR) can be used on systems running GNU/Linux and on Mac OS X. You may also be able to run it on other Unix-like operating systems, but we never tried.
For Mac OS X we provide a pre-compiled app-bundle and for GNU/Linux you have to (and for Mac OS X you can) compile the SSR from the source code.
But don't worry, with these instructions it _should_ be easy!

## GNU/Linux

The build process is fairly straightforward if you are used to GNU software. It basically consists of three steps:

1. `./configure`
1. `make`
1. `make install`

If that doesn't ring a bell, just read on!

### Prerequisites

Well, first you need a proper operating system. We recommend _Debian_ (http://www.debian.org/) or something Debian-based like _Ubuntu_ (http://www.ubuntu.com/). But the SSR should work on most modern Linux-distributions. You can also try _Arch Linux_ (http://www.archlinux.org/), if you want.
If you are reluctant to install a new operating system on your computer, you can also install any of the above-mentioned operating systems _virtually_, for example using http://www.virtualbox.org/.

The following list assumes you are using the _package manager_ of your (Debian-based) Linux distribution. It's much easier to install programs with that. However, if you prefer, you can of course also download everything as source code and compile each program yourself.

The following list is a list of packages which you should install with the package manager of your choice (`apt-get`, `aptitude`, `synaptic`, ...):

* **make**
* **g++**
* **libboost-systemx.xx-dev** / **libboost-system-dev** and **libboost-threadx.xx-dev** / **libboost-thread-dev** (at least version 1.35)
* **libqt4-dev** and **libqt4-opengl-dev** (at least version 4.2.2)
* **libecasoundc2.2-dev** or **libecasoundc-dev**
* **ecasound**
* **libxml2-dev**
* **libfftw3-dev**
* **libsndfile1-dev**
* **libjack-dev** or **libjack-jackd2-dev**
* **jackd** or **jackd1** or **jackd2**
* **pkg-config**

If you want to use the code directly from the [SSR Git repository](http://github.com/SoundScapeRenderer/ssr), you'll need even more stuff; [have](#deg) a look at [[Compiling from the Git repository]].

### Download the SSR

Currently, the SSR is in a transitory phase between versions 0.3.4 and 0.4.0. You can find the older versions at http://dev.qu.tu-berlin.de/projects/ssr/files and a _preview_ version of the new stuff at http://github.com/SoundScapeRenderer/ssr/downloads.
Sadly, the Github download section is deprecated and we are working at providing newer SSR downloads at http://spatialaudio.net/ssr.

Once you downloaded the so-called _tarball_ (a file which ends in `.tar.gz`), unpack it and change to the newly created directory:

    tar xvzf ssr-x.y.z.tar.gz
    cd ssr-x.y.z/

Of course, `x`, `y` and `z` should be replaced by the actual version number. If you are new to Unix-like operating systems, you should try _shell completion_: just start typing the beginning of the command (e.g. `tar xvzf ssr`) and hit the _Tab_-key. Wow, the whole file name gets completed!

### Compiling

Before actually compiling, you have to run

    ./configure

This checks all dependencies and prepares the system for compilation. If there is an error message, check if you have installed all prerequisites (see above).
If it still doesn't work, have a look at [[Configuring the Build Process]].
If everything went smoothly, you can continue with the next step:

    make

This will take some time (maybe a few minutes). If you have a multi-core or multi-processor computer you can speed up things by specifying the number of processes you want to use with `make -j8` (or any other number you choose).

### Installing

Until now, everything was happening in the _source directory_ (something like `ssr-x.x.x/`).
To be really useful, the SSR should be installed on the system with the command

    make install

On some systems you need root privileges for this step. However, it's easier if you set up your system to be able to do it as a normal user. On Debian, it's enough to add your username to the `staff` group. Just run this command (as root or using `sudo`): `adduser myuser staff` (replacing `myuser` by your actual user name).
On other systems you may try something like this (again, as root or using `sudo`): `chown myuser:myuser /usr/local -R` (again, replacing `myuser` by your user name).

## Mac OS X

### App Bundle

For now, there is only the old version (0.3.4) available:
https://dev.qu.tu-berlin.de/attachments/download/1287/SoundScapeRenderer-0.3.4-MacOSX-10.6-10.7-64bit.dmg

### JACK Issues

If you are using the freely available JACK from http://jackosx.com/, you may encounter problems when saving the preferences first time from any user. This can be dealt by logging to your system as an administrator and saving the first time preferences.From that on, the JACK can be started successfully from any user. Not doing so may result in a pop-up error message telling you the JACK could not be started. 

### Building from Source

Mostly, the build process is the same as for GNU/Linux.

To create an app bundle, use this command:

`./configure --enable-app-bundle`

The rest: _TODO_

For now, have a look there: http://dev.qu.tu-berlin.de/projects/ssr/wiki/SSR_for_MacOSX

## <a id="others"></a> Others

We didn't try any other operating systems, but if you did, feel free to edit this Wiki-page or drop us a note at ssr@spatialaudio.net.