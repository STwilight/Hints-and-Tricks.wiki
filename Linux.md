# Linux systems useful commands list

## mkdir command

### Create all folders in specified path with selected access mode

Next command will create all folders in specified path even ever they are not exist: `mkdir -p <Path to directory>`.  
Access mode can be assigned to the newly created directories using `-m` key: `mkdir -p <Permission bits> <Path to directory>`.  
Where:
* `<Path to directory>` – full path to the newly created directory (like, I know... `/tmp/super-secret-folder`);
* `<Permission bits>` – linux permission bits in numeric format (like `0755` or `644`).

**Source:** [linux.die.net](https://linux.die.net/man/1/mkdir)

***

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

## others

### Merge several files into one

Next command can be used to merge several files into single one:  
`cat <Path to source files> > <Path to result file>`  
Where:
* `<Path to source files>` – can contain file type mask (like `*.txt`);
* `<Path to result file>` – output file name or path to it.

**Source:** [stackexchange.com](https://unix.stackexchange.com/a/3771)

***

### View total directory size or single file size

For viewing total directory size or single file size in human-readable format, just use command:  
`du -sh <Path to directory or file>`

**Source:** [stackexchange.com](https://unix.stackexchange.com/a/185765)

***
