# ApexIsland

English · [Italiano](README.md)

ApexIsland adds a notch and a dock to Windows. The notch shows music, notifications, files, and your PC's sensors. The dock holds the apps you use most. If you like, you can also connect your phone and a dashboard you open in the browser.

ApexIsland is free.

> [!NOTE]
> ApexIsland's interface is in Italian for now. The guide gives each Italian name with its meaning.

<img src="images/notch-music.webp" width="640" alt="The notch open on music: cover art, playback controls, progress bar, and song lyrics">

**To install and set up everything, follow the [setup guide](GUIDE.md).**

- [Website](https://apexisland.rosariocampagna.duckdns.org/en/)
- [What's new](https://apexisland.rosariocampagna.duckdns.org/en/news.html)

## Download

| For | File |
|---|---|
| Windows 10 and 11 | [ApexIsland-Setup.exe](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/ApexIsland-Setup.exe) |
| Android 7 and later | [ApexIsland.apk](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/ApexIsland.apk) |
| Linux with Docker | the command below |

```sh
curl -fsSL https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/install.sh | sudo sh
```

For Docker Compose, Portainer, or a NAS, read [chapter 7 of the guide](GUIDE.md#7-server-on-linux-raspberry-pi-or-nas).

## What's here

This repository holds only the guide and the files to install. ApexIsland's source code is not public.

The display firmware includes the Arduino core for ESP32, under the LGPL 2.1 license. Each release has a file ending in `-objects.zip`. Use it to replace that library with your own version. The instructions are inside the file.

## License

ApexIsland belongs to Rosario Campagna. Read the [license](https://apexisland.rosariocampagna.duckdns.org/en/license.html) and the [third-party licenses](https://apexisland.rosariocampagna.duckdns.org/en/licenses.html).
