# ApexIsland

[English](README.en.md) · Italiano

Un notch e un dock per Windows. Il notch mostra musica, notifiche, file e sensori del PC. Il dock tiene le app che usi di più. Se vuoi, colleghi anche il telefono e una dashboard da aprire nel browser.

ApexIsland è gratis.

<img src="images/notch-music.webp" width="640" alt="Il notch aperto sulla musica: copertina, controlli, avanzamento e testo del brano">

**Per installare e configurare tutto segui la [guida alla configurazione](GUIDA.md).**

- [Sito](https://apexisland.rosariocampagna.duckdns.org/)
- [Novità](https://apexisland.rosariocampagna.duckdns.org/novita.html)

## Scaricare

| Per | File |
|---|---|
| Windows 10 e 11 | [ApexIsland-Setup.exe](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/ApexIsland-Setup.exe) |
| Android 7 e versioni successive | [ApexIsland.apk](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/ApexIsland.apk) |
| Linux con Docker | il comando qui sotto |

```sh
curl -fsSL https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/install.sh | sudo sh
```

Per Docker Compose, Portainer o un NAS leggi il [capitolo 7 della guida](GUIDA.md#7-server-su-linux-raspberry-pi-o-nas).

## Che cosa c’è qui

Questo spazio contiene solo la guida e i file da installare. Il codice di ApexIsland non è pubblico.

Il firmware del display contiene il core Arduino per ESP32, con licenza LGPL 2.1. Accanto a ogni versione trovi un file che finisce con `-objects.zip`: serve a sostituire quella libreria con una tua versione. Le istruzioni sono dentro il file.

## Licenza

ApexIsland è di Rosario Campagna. Leggi la [licenza d’uso](https://apexisland.rosariocampagna.duckdns.org/licenza.html) e le [licenze degli altri autori](https://apexisland.rosariocampagna.duckdns.org/licenze.html).
