A list of current known issues and their workarounds is found here: http://ssr.readthedocs.org/en/manual/operation.html#known-issues-linux-mac-os-x

Below follows a bit of legacy.

# Old Issues

Following issues are no issues anymore in the current SSR version.

#### SSR for Mac OS X: qt_menu.nib not found

This was fixed in MacPorts, see https://trac.macports.org/ticket/37662
Thanks to Chris Pike!

#### Compilation Error on Ubuntu and Archlinux

This issue was resolved in version 0.3.4.
Some newer distributions got more picky about the necessary `#include` commands.
If the SSR refuses to compile, add this to the file `src/gui/qopenglplotter.h` (somewhere at the beginning):

    #include <GL/glu.h>

On Mac OS X you'll need this instead:

    #include <OpenGL/glu.h>

#### Polhemus tracker does not operate with SSR

This issue was resolved in version 0.3.3, where we changed the tracker selection. Use `--tracker=polhemus` and `--tracker=intersense` respectively. The serial port can be specified with `--tracker-port=/dev/ttyUSB0` (or similar)

This can happen when both the Intersense tracker as well as the Polhemus tracker are compiled and the file `isports.ini` is apparent. The latter tells the Intersense tracker which port to use instead of the standard serial port `/dev/ttyS0`. If the `isports.ini` file lists the port to which the Polhemus tracker is connected, it can happen that something that we have not fully understood goes wrong and the Pohlemus data can not be read. In this case you can either rename the file `isports.ini` or change its content.

It might be necessary to execute `echo C > /dev/ttyS0` several times in order to make the Polhemus tracker operational again. You can check with `cat /dev/ttyS0` if it delivers data.

#### Missing GUI Buttons and Timeline

This issue was resolved in version 0.3.2, the default setting for `--enable-floating-control-panel` is chosen depending on the installed Qt version.

Different versions of Qt show different behaviour regarding OpenGL Overlays and as a result, the GUI buttons are not shown in newer Qt versions.

To overcome this limitation, we provide two GUI variants:
   * traditional GUI, can be used up to Qt 4.6.x
   * floating control panel, should be used with Qt 4.7 and above

The floating control panel is the default setting on Mac OS X, for Linux it can be activated with:

    ./configure --enable-floating-control-panel

#### OpenGL Linker Error

This issue was resolved in version 0.3.2.

On some systems, after running make, you'll get an error mentioning "glSelectBuffer".

For now, this is the solution (see also the issue below):

    ./configure LIBS=-lGL

#### IP interface isn't selected although boost libraries are installed

This is similar to the previous issue, this should be the solution:

    ./configure LIBS=-lpthread

To avoid both errors, you can use the combination:

    ./configure LIBS="-lGL -lpthread"

#### Audio files with spaces

This issue was resolved in version 0.3.2.

Please do not use audio files with spaces for scenes. Neither the filename nor the directory referenced in the scene (asd-file) should contain spaces.

