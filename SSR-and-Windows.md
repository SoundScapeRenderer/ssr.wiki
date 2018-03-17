## Possible problems

1. [ecasound](http://ecasound.seul.org/ecasound/) not available under Windows
2. Handling of files is problematic. The [`posixpathtools.h` file](https://github.com/SoundScapeRenderer/ssr/blob/master/src/posixpathtools.h) needs to be ported
3. [Jack](http://www.jackaudio.org)
4. Multithreading is not working under Windows, instead the `dummy_thread_policy` is used automatically, which means there is only one audio thread.
5. Cross-platform make
## Possible solutions to the problems

1. ecasound is responsible for playback of wav files. This is not needed as the audio input could also provided by other means such as a DAW. But I guess this would require that the DAW or whatever we use is able to work together with jack. [Ardour](https://ardour.org) might be one solution, as it [seems to be available under Windows](https://ardour.org/windows.html). ecasound can be switched of by don't defining `ENABLE_ECASOUND` in the build system.
2. In order to fix file handling the [`posixpathtools.h` file](https://github.com/SoundScapeRenderer/ssr/blob/master/src/posixpathtools.h) needs to be ported. In addition, one has to check that the correct implementation is used on each system. Maybe it is more elegant to use an external library for this, like [this one from Boost](http://www.boost.org/doc/libs/1_62_0/libs/filesystem/doc/index.htm).

   If we wait long enough, we can simply use the `filesystem` library from C++17: http://en.cppreference.com/w/cpp/filesystem
3. According to [Jack for Windows](http://jackaudio.org/faq/jack_on_windows.html) there are already native Windows applications and it's even working with ASIO audio applications. This means that DAWs could be routed to the SSR for playback, which would be a very powerful replacement for ecasound.
4. There is [SSR #57](https://github.com/SoundScapeRenderer/ssr/pull/57), which works nicely under Linux and should also work under Windows. However, on the long run this should be solved by [APF #7](https://github.com/AudioProcessingFramework/apf/issues/7).

5. The current GNU autoconf/ autotools build system is made for UNIX systems. While it might be possible to emulate a UNIX environment in Windows there are options to platform-independently generate make files. [CMAKE](https://cmake.org/) might be a good cross-platform solution.

## Parts of the SSR already running under Windows

There exist already a few examples of parts of the SSR running under Windows:

* Nhat Duc Tran, a student of Jens Ahrens, has compiled a binaural only version of the SSR (without head tracking) in JUCE, which can run under Windows as a VST-plugin or standalone: https://github.com/SoundScapeRenderer/JuceSSRPlugin

* Fiete Winter has compiled the binaural and BRS renderer as mex files to work with Matlab under Linux, Mac, and Windows. This is part of the [Binaural Simulator](https://github.com/TWOEARS/binaural-simulator) of the [Two!Ears](http://twoears.eu) project. There is also [some documentation](http://docs.twoears.eu/en/latest/binsim/install/windows/) available on how to compile the sources under Windows.

* There is a fork that uses [MXE](http://mxe.cc/) to cross compile from Linux to Windows
https://github.com/chris-hld/ssr/tree/mxe .
Here, Ecasound and head-tracker support is missing (not yet ported). Install [Jack 64 bit Windows](http://jackaudio.org/downloads/), adapt `ssr.conf` and give it a try!