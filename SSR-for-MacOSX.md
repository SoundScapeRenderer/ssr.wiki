## Starting the SSR

## Using the GUI

1. Run the JackPilot and hit start.
1. Then double-click the SoundScapeRenderer.app icon, select the renderer type, and off you go!

<!--  -->

When the SSR is started, a Terminal window displaying the standard SSR output is automatically opened. If the SSR closes with an error, it remains open for you to inspect the error messages.


The SSR and JACK must have the same sampling rate, otherwise error will be generated.

### Specifying more options on **Config files**

After double-clicking on the SSR icon you can only select the renderer type, to specify more options (and there are many more!) you should use a config file.

As a starting point, we're providing an example configuration file in Extras/ssr.conf.example, you can copy this to any of the locations given below and change the relevant settings.

Configuration files are loaded in the following order, if certain options are specified more than once, the last occurence counts:

1. `/Library/SoundScapeRenderer/ssr.conf`
1. `/etc/ssr.conf`
1. `$HOME/Library/SoundScapeRenderer/ssr.conf`
1. `$HOME/.ssr/ssr.conf`
1. the path(s) specified with the `--config` option(s)

To see all (?) possible options, have a look at the file `data/ssr.conf.example`.

## Running via Command Line (Terminal)

The .app bundle is more convenient, but brings limitations when using the command line. The included start script changes the working directory to the directory that includes the SSR .app bundle, so only absolute paths should be used on the command line.

What can be done using config files, should be done using config files.

Both the JACK and the SSR can be started on the Terminal line by using:

    open -a JackPilot
    open -a SoundScapeRenderer


If the SSR is placed in `/Applications` and was run several times already, OS X should find it.
If not, you would have to specify the full path, i.e.:

    open /Applications/SoundScapeRenderer-0.3.1/SoundScapeRenderer.app

The SSR starts with a prompt for renderer selection, with the default renderer set on the Binaural renderer. As mentioned above, on the section "Specifying more options on Config files", more options at the start up can be specified using the config file.

To start the SSR using a different renderer module and skip the prompt for the selection do:

    open -a SoundScapeRenderer --args "--binaural" 

if you want to use another renderer you can write `--brs` for Binaural Room Synthesis or `--bpb` for Binaural Playback Renderer. For details of the types and commands, you can always see in command line by using `--help`

The `--args` should always be remembered when using the Terminal in Mac IOS and the arguments should always be inclosed by "".

To also load a scene do:

     open -a SoundScapeRenderer --args "--binaural /absolute/path/to/scene" 

If the path name of the scene has spaces,then the spaces have to be escaped using backslashes!

In addition to the config files in standard locations mentioned above, you can also specify a config file on the command line:

     open -a SoundScapeRenderer --args "--config=my_config_file.conf"


When you want to record the output of the SSR and play it back again, you should always provide the .wav extension of the file name, along with the absolute path of your desired destination location for the file. As an example, if you want to run the SSR and record the out put to a file name output.wav, you would need the command given below:

     open -a SoundScapeRenderer --args "--record=/tmp/output.wav"

But if you use a relative path instead of the absolute path, the file which contains the output of the SSR will be saved inside the directory of the SoundScape Renderer in the Applications folder.

To learn more about other command line parameters, have a look at the manual: https://dev.qu.tu-berlin.de/projects/ssr/files

## Using a Head-Tracker

### Running with InterSense tracker support

Due to copyright reasons, the SSR does not come with a built-in InterSense tracker support . So first you have to build the SSR with InterSense tracker support yourself or ask someone to do it for you.

If you are using a USB-to-Serial interface with your tracker, you need to install drivers for that.
This seems to work fine for the interface made by InterSense: http://www.ftdichip.com/Drivers/VCP.htm

To check if the system sees the tracker do:

     ls -l /dev/tty.usb*

On the MacBooks tested, the serial ports were called `dev/tty.usbserial-00001004 or /dev/tty.usbserial-00002006` depending on which USB port was used.

To make the SSR use the InterSense tracker with these ports, you have two options:

1.  Using the command line (only one port can be specified):

         open -a SoundScapeRenderer --args "--tracker=intersense --tracker-port=/dev/tty.usbserial-XXXXXXXX" 

1.   Using config files:

Add these lines to a config file (multiple ports can be specified):

       TRACKER = intersense
       TRACKER_PORTS = /dev/tty.usbserial-XXXXXXXX /dev/tty.usbserial-YYYYYYYY
It's recommended to use the config file aproach - best use a global config file.


### Running with Razor AHRS tracker support

If you happen not to own a Polhemus or InterSense tracker to do your head-tracking, an alternative would be to use our DIY low-cost [Razor AHRS tracker](https://dev.qu.tu-berlin.de/projects/sf-razor-9dof-ahrs).

If you have Arduino installed on you machine, FTDI drivers will be there too. Otherwise get the driver from http://www.ftdichip.com/Drivers/VCP.htm

To check if the system sees the tracker do:

 `ls -l /dev/tty.usb*` This should give you something like /dev/tty.usbserial-A700eEhN.

To make the SSR use these Razor AHRS tracker, you have two options:

1.  Using the command line:

        open -a SoundScapeRenderer --args "--tracker=razor --tracker-port=/dev/tty.usbserial-XXXXXXXX" 

1.  Using config files:

Add these lines to a config file:

     TRACKER = intersense
     TRACKER_PORTS = /dev/tty.usbserial-XXXXXXXX
It's recommended to use the config file aproach - best use a global [config file](https://github.com/SoundScapeRenderer/ssr/wiki/Configuration-Files).

## Building the SSR on Mac OS X

The following is an overview of instructions on how and what to set up to build the SSR for Mac OS X. Currently building is supported on OS X Snow Leopard (10.6.x) and its tested with 10.6.6 and 10.6.7.

### What to install first ?

#### XCode

Tested with version 3.2.6.

Can be downloaded from http://developer.apple.com/, but you have to register as developer first. It's maybe easier to install an older XCode from an OS X install DVD (there is something called "Optional Installs") and run an update afterwards.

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

#### MacPorts ports

These ports have to be installed (dependencies are installed automatically)

* pkgconfig
* libsndfile
* fftw-3-single
* qt4-mac
* boost
* libxml2

Ports are installed using

      sudo port install <portname>

Because ports are compiled locally it may take several hours to install all ports. Issuing one command to install all ports might be more convenient:

      sudo sh -c "port install autoconf && port install automake && port install pkgconfig && port install     libsndfile && port install fftw-3-single && port install qt4-mac && port install boost && port install libxml2" 

#### Ecasound

Tested with version 2.7.2

Download from http://www.eca.cx/ecasound/

In Terminal go into the unpacked ecasound folder and do:

     ./configure

      make

      sudo make install


#### JackOSX