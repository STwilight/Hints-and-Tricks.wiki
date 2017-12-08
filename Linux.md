# Linux systems useful commands list

## screen utility

### New screen with human-readable name

For creating a new screen with human-readable name use: `screen -S '<Screen name>' <Command>` command.

**Source:** [stackoverflow.com](https://stackoverflow.com/a/3202236)

***

## ffmpeg utility

### Video streaming using ffmpeg

Running ffserver command: `ffserver -f <Config file>`.  
Where:  
* `<Config file>` – ffserver configuration file (`/etc/ffserver.conf` by default).

Launching ffmpeg stream: `ffmpeg -f <Format selecting> -i <Input source> <Output destination>`.
Where:  
* `<Format selecting>` – format type (`v4l2` is suitable);
* `<Input source>` – selecting input source (`/dev/video0` by default for video streaming from single web-cam);
* `<Output destination>` – selecting output destination (`http://<Host name>:<Port>/<Feed name>` for streaming, where:
  * `<Host name>` – host name or IP address of the streaming host (`localhost` is good choice!);
  * `<Port>` – selected port for the streaming server (from the `/etc/ffserver.conf` file, `8090` by default);
  * `<Feed name>` – name of the configured feed (from the `/etc/ffserver.conf` file, `feed1.ffm` by default).

**Source:** [acmesystems.it](https://www.acmesystems.it/ffmpeg)

***
