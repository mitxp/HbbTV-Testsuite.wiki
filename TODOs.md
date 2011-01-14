## Things still missing in the test suite (high priority)
* Subtitle tests: in broadcast as well as in streaming video
* Live video with chunked transfer coding
* video/broadcast object Z index handling
* onChannelChangeError
* onPayPositionChanged
* streaming video: return value of play() - if it returns true, at least one play state change event shall be generated
* Reuse streaming video object: e.g. create video/mp4, change type to video/mpeg and play transport stream
* application/oipfDrmAgent (OIPF 7.6 + HbbTV 8.2.3)

## Things still missing in the test suite (low priority)
* CI+ usage
* tests for HbbTV options (+DL, +PVR, +RTSP, etc.)

## Not tested by this testsuite
* JavaScript (ECMAScript 3) -- see [[http://kangax.github.com/sputniktests-webrunner/]]
* HTML/CSS rendering -- see various tests, e.g. ACID tests
* CSS spacial navigation -- we don't think this should be part of HbbTV, as it sucks :-)