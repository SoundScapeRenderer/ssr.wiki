## Possible problems

1. [ecasound](http://ecasound.seul.org/ecasound/) not available under Windows
2. Handling of files is problematic. The [`posixpathtools.h` file](https://github.com/SoundScapeRenderer/ssr/blob/master/src/posixpathtools.h) needs to be ported
3. [Jack](http://www.jackaudio.org)
4. Multithreading is not working under Windows, instead the `dummy_thread_policy` is used automatically, which means there is only one audio thread.

## Possible solutions to the problems

1. ecasound is responsible for playback of wav files. This is not needed as the audio input could also provided by other means such as a DAW. But I guess this would require that the DAW or whatever we use is able to work together with jack. [Ardour](https://ardour.org) might be one solution, as it [seems to be available under Windows](https://ardour.org/windows.html). ecasound can be switched of by don't defining `ENABLE_ECASOUND` in the build system.
2. In order to fix file handling the [`posixpathtools.h` file](https://github.com/SoundScapeRenderer/ssr/blob/master/src/posixpathtools.h) needs to be ported. In addition, one has to check that the correct implementation is used on each system. Maybe it is more elegant to use an external library for this, like [this one from Boost](http://www.boost.org/doc/libs/1_62_0/libs/filesystem/doc/index.htm).
3. ...
4. There is a branch called [C++11](https://github.com/SoundScapeRenderer/ssr/tree/c++11-threads) which should also work under Windows. <s>It is not ready yet, but if this is needed, Matthias Geier is willing to help with the implementation.</s> It is not tested yet.

## Parts of the SSR already running under Windows

There exist already a few examples of parts of the SSR running under Windows:

* Martin Bürner, a student of Jens Ahrens, has compiled a binaural only version of the SSR (without head tracking) in JUCE, which can run under Windows as a VST-plugin or standalone. Not released yet.
There will be a follow up student project at Chalmers, supervised by Jens Ahrens on this topic.

* Fiete Winter has compiled the binaural and BRS renderer as mex files to work with Matlab under Linux, Mac, and Windows. This is part of the [Binaural Simulator](https://github.com/TWOEARS/binaural-simulator) of the [Two!Ears](http://twoears.eu) project. There is also [some documentation](http://docs.twoears.eu/en/latest/binsim/install/windows/) available on how to compile the sources under Windows.