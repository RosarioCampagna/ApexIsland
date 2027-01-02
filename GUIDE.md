# ApexIsland setup guide

English · [Italiano](GUIDA.md)

This guide shows how to install ApexIsland and set it up, one module at a time. Follow the first two chapters, then read only the ones you need.

> [!NOTE]
> ApexIsland's interface is in Italian for now. This guide gives each Italian name with its meaning.

## Contents

1. [Choose what to install](#1-choose-what-to-install)
2. [Install ApexIsland on Windows](#2-install-apexisland-on-windows)
3. [Notch](#3-notch)
4. [Dock](#4-dock)
5. [Telemetry: temperatures, load, and FPS](#5-telemetry-temperatures-load-and-fps)
6. [Server on Windows](#6-server-on-windows)
7. [Server on Linux, Raspberry Pi, or NAS](#7-server-on-linux-raspberry-pi-or-nas)
8. [Connect a PC to the Server](#8-connect-a-pc-to-the-server)
9. [Phone](#9-phone)
10. [Set up the dashboard](#10-set-up-the-dashboard)
11. [Desk display](#11-desk-display)
12. [Live wallpapers](#12-live-wallpapers)
13. [Update](#13-update)
14. [Uninstall](#14-uninstall)
15. [Troubleshooting](#15-troubleshooting)

---

## 1. Choose what to install

The installer offers five modules. Each one also works on its own, and you can turn them on or off at any time.

| Module | What it does | What it needs |
|---|---|---|
| **Notch** | Music, notifications, files, clipboard, and timers at the top of the screen | nothing |
| **Dock** | Your apps at the bottom or on one side, with volume and system icons | nothing |
| **Telefono** (Phone) | Your phone becomes a trackpad and keyboard, and swaps files and text with the PC | a phone with Android 7 or later |
| **Telemetria** (Telemetry) | Reads temperatures, load, and FPS, and warns you if they get too high | MSI Afterburner for temperatures and FPS |
| **Server** | Keeps the history and serves the dashboard to your browser | one Server for the whole home |

A sixth module, **Sfondi** (Wallpapers), plays videos and web pages behind your desktop icons. You turn it on in Settings: see [chapter 12](#12-live-wallpapers).

Not sure which to pick? Start from what you want to do:

| You want | Install |
|---|---|
| a notch or a dock | **Notch**, **Dock**, or both |
| to control the PC from your phone | **Telefono** |
| to see temperatures and FPS while you play | **Notch** and **Telemetria** |
| the dashboard in the browser, with one PC | **Telemetria** and **Server** |
| an always-on dashboard for several PCs | the **Server** on Linux or Raspberry Pi, and **Telemetria** on each PC |
| the desk display | **Telemetria** and **Server**, then [chapter 11](#11-desk-display) |

> [!IMPORTANT]
> One Server per home is enough. If another computer already runs one, leave the Server module off on this PC.

---

## 2. Install ApexIsland on Windows

**Before you start:** you need Windows 11, or 64-bit Windows 10 version 2004 or later. Installation needs about 450 MB of free space. You don't need to be an administrator.

1. Download [ApexIsland-Setup.exe](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/ApexIsland-Setup.exe).
2. Open the file.
3. If a blue Windows warning appears, select **More info**. It shows up for programs that few people have downloaded.
4. In the same window, select **Run anyway**.
5. Choose the modules you want on this PC.
6. Decide whether ApexIsland can update itself, and how often it checks.
7. Select **Installa** (Install).

<img src="images/setup-modules.png" width="720" alt="The installer listing the five modules, Notch, Dock, Phone, Telemetry, and Server, each with its own checkbox">

### Finish the setup

At the end, ApexIsland lists the things only you can do. If you close the window, you find them again in **Impostazioni** (Settings), under **Moduli** (Modules).

<img src="images/setup-todo.png" width="720" alt="The to-do list after installation: pair the phone with a QR code, create your dashboard access, connect the PC to the Server, turn on temperatures and FPS">

| Item | Appears with | What to do |
|---|---|---|
| **Installa l’app sul telefono** (Install the app on your phone) | Phone | [Chapter 9](#9-phone) |
| **Crea il tuo accesso alla dashboard** (Create your dashboard access) | Server | Select **Apri la dashboard** (Open the dashboard) right away, from your PC. The first browser to get in becomes the owner. |
| **Collega il PC al Server** (Connect the PC to the Server) | Telemetry | [Chapter 8](#8-connect-a-pc-to-the-server) |
| **Temperature e FPS** (Temperatures and FPS) | Telemetry | [Chapter 5](#5-telemetry-temperatures-load-and-fps) |
| **Notifiche di Windows nel notch** (Windows notifications in the notch) | Notch | [Chapter 3](#get-windows-notifications) |

### Open the settings

1. Right-click the ApexIsland icon near the clock.
2. Choose **Impostazioni**.

Changes apply right away. You can search for a setting by name at the top left.

### Change the theme

A theme changes the look of the whole app: notch, dock, widgets, windows, and notices. There are two: **ApexIsland**, the one you start with, and **Cyberpunk**.

1. Open **Impostazioni** (Settings), then **Tema** (Theme).
2. Select a theme to see it up close. The one in use doesn't change.
3. To compare them, choose **Adesso** (Now) or **Con Cyberpunk** (With Cyberpunk) at the top.
4. If you like it, select **Usa questo tema** (Use this theme). You don't need to restart.

To go back, select **Annulla modifica** (Undo change), or open your old theme and select **Usa questo tema**.

<img src="images/settings-theme.png" width="720" alt="The Theme page in Settings, with a preview of each theme">

The ApexIsland theme has two more options. Open it to find them:

| Setting | What it changes |
|---|---|
| **Colore di accento** (Accent color) | Buttons, switches, and notification counts: **Blu** (Blue), **Indaco** (Indigo), **Ambra** (Amber), or **Mono** |
| **Materiale** (Material) | The background of the notch, dock, and windows: **Ossidiana** (Obsidian), **Grafite** (Graphite), **Acrilico** (Acrylic), or **Vetro liquido** (Liquid glass) |

With Cyberpunk, the notch opens with a neon flash. You won't see it in Remote Desktop, over a full-screen game, or with reduced animations.

---

## 3. Notch

<img src="images/notch-music.webp" width="640" alt="The notch open on music: cover art, playback controls, progress bar, and song lyrics">

Rest the mouse on the notch to widen it. Click it to open it fully.

### Choose the look and the screen

1. Open **Impostazioni** (Settings), then **Notch**.
2. At the top, choose **Tutti gli schermi** (All screens) or a single monitor.
3. Change the settings below.

| Setting | What it changes |
|---|---|
| **Mostra il notch** (Show the notch) | Turns it on or off, also on one monitor only |
| **Forma** (Shape) | **Notch**, attached to the edge, or **Isola** (Island), detached from it |
| **Dimensioni** (Size) | From 85% to 150% |
| **Con un’app a schermo intero** (With a full-screen app) | **Striscia dati** (Data strip), **Nascondi** (Hide), or **Resta visibile** (Stay visible) |
| **Ritardo di apertura** (Opening delay) | How long the mouse must rest on the notch |

<img src="images/settings-notch.png" width="720" alt="The Notch settings page, with the screen picker and the preview">

### Choose the tabs

1. Open **Impostazioni**, then **Strumenti** (Tools).
2. Turn off what you don't use. Tabs that are off disappear from the notch.

| Setting | What it does |
|---|---|
| **Area file** (File area) | Drag a file onto the notch and pick it up later, or send it to your phone |
| **Appunti** (Clipboard) | Find the latest text, links, and images you copied |
| **Avvio rapido** (Quick launch) | Open your apps, capture or record the screen |
| **Browser** | Open a web page below the notch |

<img src="images/settings-tools.png" width="720" alt="The Tools page, with a switch for each notch tab">

### Set up music

1. Open **Impostazioni**, then **Musica e audio** (Music and audio).
2. Leave **Brano in riproduzione** (Now playing) on. It works with Spotify, your browser, and other players.
3. If you want lyrics, turn on **Testi sincronizzati** (Synced lyrics).
4. In **Barra del brano** (Song bar), choose **Semplice** (Simple), **Onda** (Wave), or **Pixel**.

The same page has volume and battery alerts, microphone mute, and quick controls.

<img src="images/settings-music.png" width="720" alt="The Music and audio page, with the song bar set to Wave">

### Get Windows notifications

For now, Windows lets ApexIsland read notifications only with Developer Mode on.

1. In Windows Settings, search for **Developer Mode**.
2. Turn it on.
3. In ApexIsland, open **Impostazioni**, then **Notifiche** (Notifications).
4. Turn on **Leggi le notifiche di Windows** (Read Windows notifications).
5. Next to **Collegamento** (Connection), select **Attiva** (Enable).
6. Confirm the Windows prompt.
7. Select **Riavvia ora** (Restart now). The notch restarts and starts receiving notifications.
8. In **App importanti** (Important apps), choose the apps whose icons you want beside the notch.
9. To check that it works, select **Prova** (Test).

> [!NOTE]
> Developer Mode also lets you install apps from outside the Microsoft Store. If you leave it off, the rest of ApexIsland still works.

<img src="images/settings-notifications.png" width="720" alt="The Notifications page, with the Windows connection and the important apps">

### Add widgets and weather

1. Open **Impostazioni**, then **Widget**.
2. Turn on **Attiva i widget** (Enable widgets).
3. In **Nel notch** (In the notch), pick a widget for each of the four positions.
4. In **Sul desktop** (On the desktop), turn on the ones you want, or drag them to the desktop.
5. In **Città del meteo** (Weather city), type at least two letters.
6. Choose your city from the list.

<img src="images/settings-widgets.png" width="720" alt="The Widget page, with the four positions in the notch">

### Connect your calendar

ApexIsland reads a calendar from an address that ends in `.ics`. It can't change the calendar.

1. Open your calendar's settings. In Google Calendar, look for **Secret address in iCal format**.
2. Copy the address.
3. In ApexIsland, open **Impostazioni**, then **Promemoria** (Reminders).
4. Paste the address into **Indirizzo del calendario** (Calendar address).

<img src="images/settings-reminders.png" width="720" alt="The Reminders page, with the field for the calendar address">

> [!WARNING]
> Anyone with the secret address can read your calendar. Don't share it.

### Follow coding agents

If you use Claude Code, Codex, or Antigravity, the notch can tell you when they finish or ask a question.

1. Open **Impostazioni**, then **Agenti** (Agents).
2. Turn on **Mostra gli agenti** (Show agents).
3. Choose which agents to follow.
4. For Claude Code, select **Collega** (Connect). The notch then also tells you when it asks for permission.

### Use keyboard shortcuts

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>N</kbd> | Show or hide the notch |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>M</kbd> | Mute or unmute the microphone |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>B</kbd> | Open the notch browser |

To change them:

1. Open **Impostazioni**, then **Scorciatoie** (Shortcuts).
2. Select a key combination.
3. Press the new keys.

---

## 4. Dock

<img src="images/dock.webp" width="720" alt="The dock with eight apps, music, volume, time, and notifications">

### Set up the dock

1. Open **Impostazioni** (Settings), then **Dock**.
2. Choose **Tutti gli schermi** (All screens) or a single monitor.
3. In **Posizione** (Position), choose **Sinistra** (Left), **In basso** (Bottom), or **Destra** (Right).
4. If you want your taskbar apps, select **Importa** (Import). They replace the apps already in the dock.
5. If you want only the dock, set **Barra di Windows** (Windows taskbar) to **Nascosta** (Hidden).

When you turn off the dock, the Windows taskbar comes back.

<img src="images/settings-dock.png" width="720" alt="The Dock page, with the screen and position pickers">

### Use the dock

| You want to | Do this |
|---|---|
| move an app | Drag its icon along the dock |
| remove an app | Drag the icon off the dock and drop it |
| preview a window without opening it | Rest the mouse on the icon of an open app |
| change the volume | Turn the mouse wheel over the speaker |
| bring back a hidden dock | Move the mouse to the screen edge where the dock sits |

### Animate the apps you open and close

The dock also shows open apps that you haven't pinned. An animation makes it easier to notice when one appears or goes away. It starts turned off.

1. Open **Impostazioni**, then **Dock**.
2. Scroll down to **Contenuto** (Content).
3. In **Animazione delle app** (App animation), choose how the icon moves.

| Choice | What you see |
|---|---|
| **Nessuna** (None) | The icon appears and disappears at once |
| **Dal bordo** (From the edge) | The icon comes in from the edge of the screen and leaves the same way |
| **Sul posto** (In place) | The icon grows where it is, and shrinks when you close the app |

Pinned apps always stay in the dock, so they don't move. If **Riduci le animazioni** (Reduce animations) is on, icons change at once.

---

## 5. Telemetry: temperatures, load, and FPS

Load and memory work right away. Temperatures and FPS need MSI Afterburner, a free program.

1. Download Afterburner from [MSI's website](https://www.msi.com/Landing/afterburner/graphics-cards).
2. Run its installer.
3. Keep **RivaTuner Statistics Server** selected during installation. Without it, FPS don't show up.
4. Keep both programs open while you play.

### Choose what you see in games

<img src="images/notch-in-game.webp" width="640" alt="In a game the notch is a single line: 144 FPS, GPU 71 degrees, CPU 68 degrees, memory 21.4 GB">

1. Open **Impostazioni** (Settings), then **Notch**.
2. In **Con un’app a schermo intero** (With a full-screen app), choose **Striscia dati** (Data strip).
3. Open **Impostazioni**, then **Giochi** (Games).
4. Choose the **Stile** (Style).
5. In **Dati visibili** (Visible data), pick from **Orologio** (Clock), FPS, GPU, CPU, RAM, and **Rete** (Network).
6. For GPU and CPU, choose **Temperatura** (Temperature), **Utilizzo** (Usage), or both.

**If you use G-Sync** and play in borderless windowed mode, choose **Nascondi** (Hide) in step 2. The data strip is a window over the game, and on NVIDIA cards that can stop G-Sync from following your FPS.

<img src="images/settings-games.png" width="720" alt="The Games page, with the strip style and the visible data">

### Get a warning when the PC runs hot

On the **Giochi** page, turn on **Incidenti e processi** (Incidents and processes). The notch then warns you and shows the heaviest programs.

You change the thresholds in the dashboard, as described in [chapter 10](#change-the-incident-thresholds).

---

## 6. Server on Windows

Choose this if you have one PC, or if that PC stays on most of the time.

1. Turn on the **Server** module during installation, or later in **Impostazioni** (Settings), **Moduli** (Modules).
2. Open the dashboard right away from the same PC. You have 15 minutes, and the first browser in becomes the owner.
3. Connect the PC, as described in [chapter 8](#8-connect-a-pc-to-the-server).

### Open the dashboard from other devices

At first, the Server answers only its own PC. To use a tablet, another computer, or the display, turn on home network access.

1. In the dashboard, open **Dispositivi** (Devices).
2. Next to **Rete di casa** (Home network), select **Attiva** (Turn on).
3. Confirm in the Windows prompt, called "Network Command Shell". This step needs an administrator.
4. Copy the address that appears.
5. Open that address on the other device.
6. On the PC, select **Aggiungi un telefono o un browser** (Add a phone or browser).
7. Type the eight-character code on the other device.

If the PC joins a different network, such as at a café, the Server again answers only that PC.

---

## 7. Server on Linux, Raspberry Pi, or NAS

Choose this if you have several PCs, or a computer that is always on.

**Before you start:** you need a 64-bit system (arm64 or x86-64) with Docker and the compose plugin. If Linux or Raspberry Pi has no Docker, install it with this command:

```sh
curl -fsSL https://get.docker.com | sudo sh
```

There are two ways. The first does everything for you and can keep the Server updated. The second suits Portainer, NAS devices, and people who already use Docker Compose.

### Method A: one command

1. On the computer that will host the Server, run:

   ```sh
   curl -fsSL https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/install.sh | sudo sh
   ```

2. Answer the question about automatic updates.
3. Within 15 minutes, open the address shown at the end. The first browser in becomes the owner.
4. In your router, reserve that address for the computer. If it changes, PCs and phones can't find the Server.

If ports 80 and 443 are taken, the installer tries others and shows them in the final address. To choose them yourself:

```sh
curl -fsSL https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/install.sh | sudo sh -s -- install --http-port 8080 --https-port 8443
```

<details>
<summary><b>All commands and options</b></summary>

| Command | What it does |
|---|---|
| `sudo apexisland-server install` | Changes ports, address, or updates |
| `sudo apexisland-server update` | Looks for a new version and installs it |
| `sudo apexisland-server reset-owner` | Reopens first-time setup for 15 minutes, if no one is an administrator anymore |
| `sudo apexisland-server remove` | Uninstalls the Server and keeps the data |
| `sudo apexisland-server remove --purge` | Uninstalls the Server and deletes the data permanently |
| `sudo apexisland-server help` | Lists all commands |

| `install` option | What it does |
|---|---|
| `--http-port 8080 --https-port 8443` | Uses ports other than 80 and 443 |
| `--address http://192.168.1.20/` | Uses this address instead of the detected one |
| `--updates daily`, `weekly` or `monthly` | Updates itself at this frequency |
| `--updates notify` | Doesn't update, but tells you in the dashboard |
| `--updates never` | Never checks |
| `--yes` | Asks no questions |

</details>

### Method B: Docker Compose, Portainer, or NAS

1. Create a folder, for example `apexisland`.
2. Download [compose.yaml](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/compose.yaml) into it. You don't need to edit the file.
3. Find the computer's address on your home network. On Linux, run this command:

   ```sh
   hostname -I
   ```

   Take the first address, which usually starts with `192.168.`.

4. In the same folder, create a text file named `.env`, with the leading dot.
5. Write the address in that file:

   ```ini
   APEXISLAND_PUBLIC_URL=http://192.168.1.20/
   ```

6. Start the Server:

   ```sh
   docker compose up -d
   ```

7. Within 15 minutes, open that address in your browser. The first browser in becomes the owner.
8. In your router, reserve that address for the computer.

**In Portainer:**

1. Create a stack.
2. Paste the contents of `compose.yaml`.
3. Add the same values under **Environment variables**. You don't need the `.env` file.

#### What you can put in `.env`

Only the first line is required.

| Name | Default | What it is for |
|---|---|---|
| `APEXISLAND_PUBLIC_URL` | none | The address PCs, phones, and displays use to reach the Server |
| `APEXISLAND_HTTP_PORT` | `80` | The port for browsers and displays |
| `APEXISLAND_HTTPS_PORT` | `443` | The encrypted port for the phone app |
| `APEXISLAND_TIME_ZONE` | `Europe/Rome` | The time zone |
| `APEXISLAND_UPDATE_CHECK` | `weekly` | How often to look for new versions: `daily`, `weekly`, `monthly` or `never` |

If you change the first port, put it in the address too:

```ini
APEXISLAND_PUBLIC_URL=http://192.168.1.20:8080/
APEXISLAND_HTTP_PORT=8080
APEXISLAND_HTTPS_PORT=8443
```

> [!IMPORTANT]
> Don't use `localhost`, `127.0.0.1` or an internal Docker address in `APEXISLAND_PUBLIC_URL`. Docker addresses usually start with `172.`. Other devices can't reach any of these.

#### Useful commands

Run these in the folder that contains `compose.yaml`.

| Command | What it does |
|---|---|
| `docker compose ps` | Shows whether the Server is running |
| `docker compose logs -f` | Shows the Server's messages |
| `docker compose restart server` | Restarts the Server |
| `docker compose down` | Stops it and keeps the data |
| `docker compose down -v` | Stops it and **deletes the data permanently** |

### Open the firewall

If `ufw` is active on the computer, run this command. PCs and displays need it to find the Server on their own:

```sh
sudo ufw allow 47321/udp
```

> [!CAUTION]
> Don't open the Server's ports to the internet. To use it away from home, connect through your network's VPN.

---

## 8. Connect a PC to the Server

Repeat these steps on each PC whose data you want to see.

1. Install ApexIsland on the PC with the **Telemetria** (Telemetry) module.
2. If the Server is on another computer, leave the **Server** module off. The installer looks for the one on your network.
3. At the end, next to **Collega il PC al Server** (Connect the PC to the Server), select **Collega** (Connect). The dashboard opens, and a code appears in a corner of the screen.
4. If the dashboard asks you to sign in, use an already paired browser or enter a code.
5. Check that the dashboard shows the same code.
6. If the codes match, select **Aggiungi** (Add). If they differ, select **Rifiuta** (Reject).

After a few seconds, the PC appears on the dashboard's **Adesso** (Now) page.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dashboard-game-dark.webp">
  <img src="images/dashboard-game-light.webp" width="720" alt="The dashboard during a game, with temperature and FPS charts">
</picture>

---

## 9. Phone

You need a phone with Android 7 or later, on the same network as the PC. The **Telefono** (Phone) module must be on, on the PC.

1. On your phone, download [ApexIsland.apk](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/ApexIsland.apk).
2. Open the file.
3. When Android asks, allow installs from this source and continue.
4. On the PC, open the notch's **Telefono** tab. Without a notch, right-click the icon by the clock. Choose **Telefono, file e appunti** (Phone, files, and clipboard).
5. Select **Mostra il codice** (Show the code).
6. If Windows asks for network permission, select **Allow**.
7. In the app, tap **Inquadra il codice** (Scan the code).
8. Point the phone at the code on the PC screen.

If the PC is already connected to a Server, the same code also turns on temperatures and incidents. So [connect the PC first](#8-connect-a-pc-to-the-server).

<p>
  <img src="images/phone-overview.webp" width="240" alt="The app's overview tab, with FPS, temperatures, memory, and network">
  <img src="images/phone-deck.webp" width="240" alt="The app's Comandi (Controls) tab: trackpad, current song, and four buttons">
</p>

**With several PCs**, scan the code on each one, then switch between them in the app.

**Away from home**, the app works through your network's VPN, if you have one.

**To unpair a phone**, open **Telefono** on the PC and select **Scollega** (Unpair). The phone's key stops working, and you need a new QR code to use it again.

---

## 10. Set up the dashboard

### Add more devices

1. Open **Dispositivi** (Devices).
2. Choose what to add. For a display, follow [chapter 11](#11-desk-display).

You can set the access level of each browser or phone:

| Level | What it can do |
|---|---|
| **Amministratore** (Administrator) | Everything, including adding, renaming, and removing devices |
| **Utente** (User) | See the data, mark an incident as read, use **Analizza** (Analyze), and save display pages |
| **Solo lettura degli incidenti** (Incidents, read only) | See the data and mark an incident as read |

<img src="images/dashboard-add-device.png" width="480" alt="The Add a device panel: a PC, a phone or browser, a display">

### Change the incident thresholds

ApexIsland opens an incident when a value stays above the threshold for the time you chose.

1. Open **Impostazioni** (Settings), then **Incidenti** (Incidents).
2. Choose the PC.
3. Edit **Soglia** (Threshold), **Rientro** (Recovery), and **Durata** (Duration). The incident ends when the value drops below the recovery value.
4. If a program loads the PC for reasons you know, add it to **Processi attesi** (Expected processes).
5. Select **Salva** (Save).

By default, GPU and CPU have an 85 °C threshold, an 80 °C recovery value, and a duration of 30 seconds.

<img src="images/dashboard-thresholds.png" width="720" alt="The GPU and CPU thresholds in the dashboard">

### Get Telegram messages

Telegram warns you when a PC stops responding, and sends you the result of each analysis.

1. In Telegram, message [@BotFather](https://t.me/BotFather), create a bot, and copy the token.
2. Open the chat with your bot and send it a message. Until you do, it can't write to you.
3. Ask [@userinfobot](https://t.me/userinfobot) for your chat number.
4. In the dashboard, open **Impostazioni**, then **Telegram**.
5. Turn on **Invia messaggi su Telegram** (Send messages on Telegram).
6. Next to **Token del bot** (Bot token), select **Imposta** (Set).
7. Paste the token.
8. In **Chat**, type the number.
9. Select **Salva**.
10. Select **Invia messaggio di prova** (Send test message).

<img src="images/dashboard-telegram.png" width="720" alt="The Telegram page, with the bot token and the chat number">

### Have incidents analyzed

The Server can send an incident summary to an AI service and keep the answer. It works with any OpenAI-compatible service, including a model on a computer at home, for example with llama.cpp.

1. Open **Impostazioni**, then **Analisi con IA** (AI analysis).
2. In **Indirizzo del server** (Server address), type the service address, for example `http://192.168.1.20:8080`.
3. Next to **Chiave** (Key), select **Imposta**.
4. Paste the service key. If the service needs none, type any word, because analysis stays off without a key.
5. In **Modello** (Model), type the model name. If you leave it empty, the Server uses the first available one.
6. Select **Salva**.
7. Select **Prova l’IA** (Test the AI).

<img src="images/dashboard-ai.png" width="720" alt="The AI analysis page, with address, key, and model">

From then on, every incident has an **Analizza** button. If you set nothing up, no data is sent.

<img src="images/dashboard-incident.png" width="720" alt="An incident in the dashboard, with the chart, the processes, and the Analyze button">

### Save a backup

1. Open **Impostazioni**, then **Backup**.
2. Download the `.zip` file.
3. Keep it on another computer. You need it to reinstall the Server or to roll back.

The file holds devices, incidents, display pages, and settings. The AI key and the Telegram token are left out, unless you choose to include them.

---

## 11. Desk display

<p>
  <img src="images/display-game.webp" width="340" alt="The display's Gioco (game) page: 144 FPS, GPU 74 degrees, CPU 66 degrees">
  <img src="images/display-desktop.webp" width="340" alt="The display's Desktop page, with the temperatures of the last 15 minutes">
</p>

### What you need

- an ESP32-C3 DevKit board
- a 3.5-inch touchscreen for Raspberry Pi, 480 × 320, marked "3.5inch RPi Display". Screens of this type are also sold as MPI3501
- a USB cable that carries data, because some only charge
- Chrome or Edge
- a PC already connected to the Server. If the Server is on Windows, first turn on [home network access](#open-the-dashboard-from-other-devices)

This is the combination we tested. The program also offers other ESP32 boards, which we haven't verified yet.

Before you buy the screen, check that its controller is an ILI9486 and its touch controller an XPT2046. Other models have the same connector but a different controller, so they might not work.

### Wire it up

This screen is made to plug onto a Raspberry Pi, but you don't need one here: wires connect its 26-pin connector to the ESP32 board.

The pins have the same numbers as on a Raspberry Pi, shown in the [Raspberry Pi pin diagram](https://pinout.xyz/). If you look at the connector from the side with the holes, the diagram is mirrored.

> [!WARNING]
> The screen runs on 5 V, but its signals are 3.3 V. Never put 5 V on a data pin. Leave the pins that aren't in the table unconnected. Connect the wires with the USB cable unplugged.

| Display pin | Signal | Board pin |
|---|---|---|
| 2 and 4 | Power | 5V |
| 6, 9, 14, 20, 25 | Ground | G |
| 23 | SCLK | GPIO4 |
| 19 | MOSI | GPIO6 |
| 21 | MISO, for touch only | GPIO5 |
| 24 | LCD_CS | GPIO7 |
| 18 | LCD_RS | GPIO3 |
| 22 | RESET | GPIO1 |
| 26 | TP_CS, for touch only | GPIO10 |

### Install the firmware

1. Connect the display to the PC with the USB cable.
2. From the Start menu, open **Installa un display** (Install a display).
3. Select **Riconosci il display** (Detect the display) and choose the port. It's usually called "USB-SERIAL CH340" or "CP210x".
4. Check what is on the board. If it's the wrong one, close the window: nothing has been written yet.
5. Select **Installa ApexIsland** (Install ApexIsland).
6. Confirm. With an ESP32 chip, also choose the board, because several models use that chip.
7. Choose the Wi-Fi network and type the password. The display uses only 2.4 GHz networks.
8. In the dashboard, open **Dispositivi** (Devices).
9. Compare the code there with the code on the display.
10. If they match, select **Accetta** (Accept).

Installing erases Wi-Fi and pairing. To update a display that already works, use the dashboard.

To change only the Wi-Fi network:

1. Repeat steps 1 to 3 above.
2. Select **Cambia rete Wi-Fi** (Change Wi-Fi network).

### Change the display pages

1. In the dashboard, open **Dispositivi**.
2. Select **Editor del display** (Display editor).

---

## 12. Live wallpapers

The **Sfondi** (Wallpapers) module plays a video or a web page behind your desktop icons. It starts turned off.

1. Open **Impostazioni** (Settings), then **Moduli** (Modules), and turn on **Sfondi**.
2. Open the **Sfondi** page.
3. If you have more than one screen, set **Disposizione** (Layout) to **Uno per schermo** (One per screen), **Uguale su tutti** (Same on all), or **Esteso** (Stretched).
4. In the preview, select a screen, then pick a video, a web page saved on your PC, or a wallpaper zip. To change the wallpaper, select the screen again. To remove it, use the trash button.

<img src="images/settings-wallpaper.png" width="720" alt="The Sfondi page: two screens to select, each with its own video, and the layout">

If you downloaded a wallpaper as a zip, you don't need to extract it. ApexIsland keeps its contents, so you can delete the zip once you've picked it.

Wallpapers never play sound, and web pages don't react to the mouse.

> [!NOTE]
> A web page can connect to the internet. Use only pages you trust.

### Use less power

A wallpaper covered by your windows always pauses. These options are already on:

| Option | What it does |
|---|---|
| **Video alla risoluzione dello schermo** (Video at screen resolution) | If a video is larger than your screen, ApexIsland makes a copy at the right size. The original doesn't change |
| **Pausa con un’app a schermo intero** (Pause with a full-screen app) | During a game or a film, the wallpapers pause on every screen |
| **Pausa a batteria** (Pause on battery) | Appears on laptops. The wallpaper resumes when you plug in the charger |

### Switch from Lively Wallpaper

The two programs can't show a wallpaper at the same time. While Lively Wallpaper is open, ApexIsland's wallpapers stay off.

1. On the **Sfondi** page, select **Importa** (Import). Nothing changes in Lively Wallpaper.
2. Close Lively Wallpaper. ApexIsland's wallpapers start on their own.
3. If Lively Wallpaper opens with Windows, turn that option off in its settings.

---

## 13. Update

| What | How |
|---|---|
| ApexIsland on Windows | Open **Impostazioni** (Settings), **Aggiornamenti** (Updates). Turn on **Aggiornamento automatico** (Automatic updates) and choose how often to check. |
| Phone app | The app offers you the new version when you open it |
| Server with `install.sh` | On its own, if you chose that. Otherwise `sudo apexisland-server update` |
| Server with Docker Compose | `docker compose pull`, then `docker compose up -d` |
| Display | In the dashboard, open **Dispositivi** (Devices) and select **Aggiorna** (Update) below the display’s name. Read the question that appears, then confirm with **Aggiorna il display** (Update the display) |

All modules on Windows update together. If the new version doesn't start, ApexIsland restores the previous one.

The Server on Linux and Docker has its own version number. It updates only when the Server itself changes, so the number may differ from the one you see in Windows.

---

## 14. Uninstall

**One module only:** open **Impostazioni** (Settings), **Moduli** (Modules), and turn it off.

**All of ApexIsland:**

1. In Windows Settings, open the list of installed apps.
2. Find ApexIsland.
3. Select **Uninstall**.
4. Choose whether to keep the settings and Server data. If you don't keep them, they are deleted permanently.

The Windows taskbar comes back. Files received from your phone stay in the Downloads folder.

**The Server on Linux:** `sudo apexisland-server remove`, or `docker compose down` if you used Docker Compose.

---

## 15. Troubleshooting

<details>
<summary><b>Temperatures and FPS don't show</b></summary>

Check that MSI Afterburner and RivaTuner are open. FPS show only while a game is running.
</details>

<details>
<summary><b>The Windows taskbar doesn't come back</b></summary>

1. Open **Impostazioni** (Settings), then **Dock**.
2. At the bottom of the page, select **Ripristina** (Restore).
</details>

<details>
<summary><b>I can't see the notch anymore</b></summary>

1. Press <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>N</kbd>.
2. If it doesn't come back, open **Impostazioni** from the icon near the clock.
3. Open **Notch**.
4. Turn on **Mostra il notch** (Show the notch).
</details>

<details>
<summary><b>The phone can't find the PC</b></summary>

Check that both are on the same network and that the Phone module is on. Some guest networks stop devices from talking to each other, so use the main one.
</details>

<details>
<summary><b>The dashboard's first-time setup expired</b></summary>

The 15 minutes start again when you restart the Server, and your data stays.

- **Windows:** turn the Server module off and on again in **Impostazioni**, **Moduli** (Modules).
- **Linux with `install.sh`:** `sudo docker restart apexisland`
- **Docker Compose:** `docker compose restart server`
</details>

<details>
<summary><b>No browser is an administrator anymore</b></summary>

- **Linux with `install.sh`:** `sudo apexisland-server reset-owner`
- **Docker Compose:** run the two commands below.

```sh
docker compose exec server touch /data/reset-owner
docker compose restart server
```

Then open the dashboard within 15 minutes.
</details>

<details>
<summary><b>The Server on Linux doesn't start</b></summary>

If a port is taken, choose another as described in [chapter 7](#7-server-on-linux-raspberry-pi-or-nas). To read the reason, use `sudo docker logs apexisland`.
</details>

<details>
<summary><b>PCs and displays can't find the Server</b></summary>

Check that the Server's address hasn't changed, and reserve it in your router. If you use `ufw`, [open port 47321](#open-the-firewall).
</details>

<details>
<summary><b>The display won't install</b></summary>

Hold the board's **BOOT** button while you select **Installa ApexIsland**. Release it when writing starts. If the port list is empty, the USB converter driver is missing: CH340 or CP210x.
</details>

<details>
<summary><b>The display won't connect to Wi-Fi</b></summary>

The display sees only 2.4 GHz networks. If your router broadcasts only at 5 GHz, turn on the other band too.
</details>
