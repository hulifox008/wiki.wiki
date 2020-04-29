## Get RTSP stream from IP camera and save to file:
```
ffmpeg -rtsp_transport tcp -i rtsp://admin:admin@192.168.1.159/11 -c:v copy -an -fflags +genpts+igndts output.mkv
```

## Get RTSP stream from IP camera and restream it point 2 point:
**Use UDP:**
```
ffmpeg -rtsp_transport tcp -i rtsp://admin:admin@192.168.1.159/11 -c:v copy -an -fflags +genpts+igndts  -f mpegts udp://192.168.1.20:5544
```
This will start send UDP packets to 192.168.1.20:5544. Client can be started later:
```
mplayer -cache 5000 udp://0.0.0.0:5544
```
or:
```
ffplay -i udp://0.0.0.0:5544
```

**Use TCP:**

The viewer end needs to be started first in listen mode:
```
mplayer -cache 5000 ffmpeg://tcp://0.0.0.0:5544?listen
```
Then start sending video:
```
ffmpeg -rtsp_transport tcp -i rtsp://admin:admin@192.168.1.159/11 -c:v copy -an -fflags +genpts+igndts  -f mpegts tcp://192.168.1.20:5544
```
Either end exists will also cause the other end to exit, since the TCP connection is disconnected.