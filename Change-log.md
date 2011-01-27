# Change Log
This page lists all changes on the test suite.

# v1.3.5 (2011-01-27)
* Video swapping and scaling: fixed broken CSS left positioning for video, clarified text describing video position
* Streaming video playback events: do not display data from previous test step
* Streaming audio/video formats: removed some old test videos, added new video for live video streaming test
* Fixed boundarytesturls setting in settings.js

# v1.3.4 (2011-01-19)
* Font rendering: used correct letter gothic 12 pitch font in reference image
* Streaming Video Playback Events: removed onPlaySpeedChanged event test

# v1.3.3 (2011-01-05)
* fixed extraSD/HDVideoDecodes detection in OIPF capabilities

# v1.3.2 (2010-12-28)
* Streaming video playback events: added more invalid video tests to check the different values of the video/broadcast error variable (thanks to PPAT)
* Video swapping and scaling: added display for expected video position, added video clipping test

# v1.3.1 (2010-12-17)
* Get and set channel: added missing tests for currentChannel via privateData / nextChannel / prevChannel / setVolume
* OIPF Capabilities: added missing tests for number of SD/HD video decoders
* StreamEvent: added missing test for listening via dvb URL

# v1.3.0 (2010-12-16)
* Video controls: bugfix when seeking: offset is in milliseconds (thanks to Toshiba)
* Application manager: use createChannelObject in broadcast-independent app, instead of channel list which is not available (thanks to Sony)
* added tests for OIPF configuration and OIPF parental control (thanks to Sony for providing test material)
* Fixed JS bug in about/index.php

# v1.2.0 (2010-12-13)
* User agent: fixed verification of video player (thanks to Toshiba) and verification of user agent string (thanks to VideoWeb)
* Client SSL certificate: updated certificate, as old certificate expired
* Added added missing fast_forward / rewind keys to keycodes.js (thanks to Sony)
* added AVComponents test (thanks to Sony for providing test material)
* updated about page to include contributors and app source

# v1.1.1 (2010-12-09)
* Application manager: fixed access to getFreeMem (thanks to hyperpanel 
* Streaming video playback events: wait till video starts playing before actually pausing it (thanks to Sony)
* Streaming video/audio formats: fixed audio mp4 content type (thanks to Sony)
* dvb URLs: fixed component tag (thanks to Toshiba)

# v1.0.0 (2010-11-23)
* initial release