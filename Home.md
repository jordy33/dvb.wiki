Welcome to the dvb wiki!


NBC config
```
pipe:///storage/.kodi/addons/tools.ffmpeg-tools/bin/ffmpeg -loglevel fatal -i http://hisakatano:linuxsat@192.168.100.27:9981/stream/channelid/589885224?profile=pass -c:v copy -c:s copy -c:d copy -c:t copy -filter_complex [0:1][0:2][0:3]amerge=inputs=3,pan=5.1|FL=c0|FR=c1|FC=c2|LFE=c3|BL=c4|BR=c5 -c:a ac3 -mpegts_flags system_b -f mpegts pipe:1
```
