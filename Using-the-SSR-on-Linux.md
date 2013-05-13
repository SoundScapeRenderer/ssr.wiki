
###Using the SSR with different audio clients

This page contains some short description how to connect your own audio files with the SSR using different audio players.

#### VLC media player
How to connect the SSR in binaural playback mode with the own audio library using jack and vlc media player:

After installing Jack and the SSR (with all needed components: _see_ [SSR Installation](https://github.com/SoundScapeRenderer/ssr/wiki/Installation))
it is necessary to install the vlc media player with its jack plugin (for example UBUNTU):

1.  `sudo apt-get install vlc vlc-plugin-jack`

    (or use the packet manager of your choice instead of the command line
     and install: vlc and vlc-plugin-jack)

2.  After installing open vlc media player and navigate to
	Tools->Preferences
    Select "All" on the bottom left corner
    In the appearing menu on the left navigate to "Audio"->"Output Module" and extend it by using "+" 

3.  In the submenu of "Output Module" select "JACK" and replace "system" by
    "Binaural-Renderer" in the "Connect to clients matching"-box. Do not forget to    	  enable "Automatically connect to writable clients" above.
    (Otherwise you have to connect the audio output of vlc with the SSR input    	 after every played audio file using jack.)

    ( _Note_: If you want to use another Renderer, e.g. for WFS, you have to enter "WFS-Renderer" in the box) ![VLC player preferences](images/screenshot_vlc.png)



4.  Save your changes.

5.   Start everything together using the command line:

    `qjackctl -s & vlc & ssr --gui /"path_of_your_scene_file(s)"/stereo.asd &`

    This will start jack, vlc and the ssr with the GUI and a provided stereo scene (TODO: LINK) (stereo.asd)

6.  Open an audio file in vlc and press play  
    

#### iTunes
TODO

#### mPlayer
TODO 
