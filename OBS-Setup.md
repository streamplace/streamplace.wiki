# How to setup OBS for desktop streaming

1. Open OBS
2. Settings > Stream
3. Leave this open, and open a browser
>  1. Go to [Stream Place login](https://stream.place/login)
>  2. Login
>  3. Go to [Live Dashboard](https://stream.place/live)
>  4. Click "Stream from OBS"
>  5. Bearer Token > Click Generate Stream Key
>  6. This will now be copied to your clip board
4. Go back to the OBS > Settings > Stream
>  1. Service        :  WHIP
>  2. Server         :  https://stream.place
>  3. Bearer Token   :  _Paste from clipboard_
5. Go to OBS > Settings > Output
>  1. Output Mode           :  Select Advanced from the Drop Down
>  2. Streaming Tab
>>  1. Streaming Settings
>>>    1. Audio Encoder      : 
>>>    2. Video Encoder      : 
>>  1. Encoder Settings
>>>    1. Rate Control       : CBR
>>>    2. Keyframe Interval  : 1s
>>>    3. x264 Options       : bframes=0

## Windows
## macOS
## Linux

### Multi-Streaming
Currently there are two OBS Plugins to support Mutli-Streaming
* [OBS Resources - Multiple RTMP outputs plugin](https://obsproject.com/forum/resources/multiple-rtmp-outputs-plugin.964/) | [GitHub Releases - obs-multi-rtmp](https://github.com/sorayuki/obs-multi-rtmp/releases/)
* [Aitum Multistream Plugin](https://aitum.tv/products/multi)
