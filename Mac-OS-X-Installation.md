##<a id="mac"></a> Mac OS X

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

## Others

We didn't try any other operating systems, but if you did, feel free to edit this Wiki-page or drop us a note at ssr@spatialaudio.net