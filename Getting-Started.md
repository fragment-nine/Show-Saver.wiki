## Getting Started

1. Start by downloading the latest release, click "Source Code (zip)" here: [Latest Release](https://github.com/fragment-nine/Show-Saver/releases/latest) or if you're feeling frisky, you can test new, less stable features with beta builds. The latest can be found [Here](https://github.com/fragment-nine/Show-Saver/releases).
2. Download and install TouchDesigner if you haven't already. Show-Saver is currently built on 2023.11760 which you can get from the [Archive](https://derivative.ca/download/archive) but should work without issue on the [Latest Version](https://derivative.ca/download). All features will work in the free Non-Commercial license for testing. Once you're using it in a commercial environment, per their EULA, you must purchase at least commercial playback license for $300 (TouchPlayer) or a full editing license for $600.
3. Once you open ShowSaver by clicking on ShowSaver.toe, select your audio and video devices, you may select up to 3 audio devices but only 1 is required. Make sure you select the library first
4. You will then need to route which channels contain timecode and program audio
5. Fill in the Track Master with the timecode start points for all your sections. (Make sure the start point is BEFORE the first frame of timecode that will hit. If pre-roll happens 2 seconds before the hour mark, make sure it is at least one frame before the first received frame)
6. Set the record folder or your files will go nowhere
7. Toggle on or off the files that you want to record. You can record all 4 simultaneously if desired. Your options are:
* Short PGM - Files are broken up per song, timecode is burned into the video but only program audio is tracked to the file
* Short TC - Same video behavior but with TC on the left channel and PGM on the right
* Long PGM - Same as short but the file does not stop between songs. This is useful to get a full show recording or capture transitions. It will stop 3 hours after no timecode or when you press manual stop.
* Long TC - Same as long PGM but with TC on the left channel and PGM on the right.
