##<a id="mac"></a> Mac OS X

This assumes you are using the precompiled SSR App for OS X. If you want to build the SSR yourself, have a look at this [section](https://github.com/SoundScapeRenderer/ssr/wiki/Building-the-SSR-from-scratch#building-the-ssr-on-mac-os-x).

### App Bundle

For now, there is only the old version (0.3.4) available:
https://dev.qu.tu-berlin.de/attachments/download/1287/SoundScapeRenderer-0.3.4-MacOSX-10.6-10.7-64bit.dmg

### Installation

The installation should be straightforward. Just double-click on the .dmg file and drag the SoundScapeRenderer-x.x.x folder to your Applications folder. Done.

The .app bundle can be placed anywhere, but spaces in path names might cause trouble, so it's better to avoid them. Another thing is that OS X sort of adds apps placed in the `/Applications` folder to the environment, so lets assume you put the SSR there.

You'll also need JACK (http://jackosx.com/, be sure to get the 64 bit version).

### JACK Issues

If you are using the freely available JACK from http://jackosx.com/, you may encounter problems when saving the preferences first time from any user. This can be dealt by logging to your system as an administrator and saving the first time preferences.From that on, the JACK can be started successfully from any user. Not doing so may result in a pop-up error message telling you the JACK could not be started. 

### Building from Source

Mostly, the build process is the same as for GNU/Linux.

To create an app bundle, use this command:

`./configure --enable-app-bundle`

The rest: _TODO_

For now, have a look here: http://dev.qu.tu-berlin.de/projects/ssr/wiki/SSR_for_MacOSX

## Others

We didn't try any other operating systems, but if you did, feel free to edit this Wiki-page or drop us a note at ssr@spatialaudio.net