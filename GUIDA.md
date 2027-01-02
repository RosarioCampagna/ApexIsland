# Guida alla configurazione di ApexIsland

[English](GUIDE.md) · Italiano

Qui trovi tutto quello che devi fare per installare ApexIsland e configurarlo, un modulo alla volta. Segui i primi due capitoli, poi vai soltanto a quelli che ti servono.

## Indice

1. [Scegliere che cosa installare](#1-scegliere-che-cosa-installare)
2. [Installare ApexIsland su Windows](#2-installare-apexisland-su-windows)
3. [Notch](#3-notch)
4. [Dock](#4-dock)
5. [Telemetria: temperature, carico e FPS](#5-telemetria-temperature-carico-e-fps)
6. [Server su Windows](#6-server-su-windows)
7. [Server su Linux, Raspberry Pi o NAS](#7-server-su-linux-raspberry-pi-o-nas)
8. [Collegare un PC al Server](#8-collegare-un-pc-al-server)
9. [Telefono](#9-telefono)
10. [Configurare la dashboard](#10-configurare-la-dashboard)
11. [Display da scrivania](#11-display-da-scrivania)
12. [Sfondi animati](#12-sfondi-animati)
13. [Aggiornare](#13-aggiornare)
14. [Disinstallare](#14-disinstallare)
15. [Risolvere i problemi](#15-risolvere-i-problemi)

---

## 1. Scegliere che cosa installare

L’installatore propone cinque moduli. Ognuno funziona anche da solo, e puoi attivarli o disattivarli quando vuoi.

| Modulo | A che cosa serve | Di che cosa ha bisogno |
|---|---|---|
| **Notch** | Musica, notifiche, file, appunti e timer in cima allo schermo | niente |
| **Dock** | Le tue app in basso o su un lato, con volume e icone di sistema | niente |
| **Telefono** | Il telefono diventa trackpad e tastiera, e scambia file e testi con il PC | un telefono con Android 7 o versioni successive |
| **Telemetria** | Legge temperature, carico e FPS, e avvisa se salgono troppo | MSI Afterburner per temperature e FPS |
| **Server** | Conserva lo storico e apre la dashboard nel browser | un solo Server per tutta la casa |

Un sesto modulo, **Sfondi**, mostra video e pagine web dietro le icone del desktop. Lo attivi dalle Impostazioni: leggi il [capitolo 12](#12-sfondi-animati).

Non sai quali scegliere? Parti da quello che vuoi ottenere:

| Vuoi | Installa |
|---|---|
| un notch o un dock | **Notch**, **Dock** o entrambi |
| comandare il PC dal telefono | **Telefono** |
| vedere temperature e FPS mentre giochi | **Notch** e **Telemetria** |
| la dashboard nel browser, con un solo PC | **Telemetria** e **Server** |
| la dashboard di più PC, sempre accesa | il **Server** su Linux o Raspberry Pi, e **Telemetria** su ogni PC |
| il display da scrivania | **Telemetria** e **Server**, poi il [capitolo 11](#11-display-da-scrivania) |

> [!IMPORTANT]
> In casa basta un Server. Se ne hai già uno su un altro computer, lascia disattivato il modulo Server su questo PC.

---

## 2. Installare ApexIsland su Windows

**Prima di cominciare:** serve Windows 11, oppure Windows 10 a 64 bit dalla versione 2004. Durante l’installazione occorrono circa 450 MB liberi. Non serve essere amministratore.

1. Scarica [ApexIsland-Setup.exe](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/ApexIsland-Setup.exe) e aprilo.
2. Se compare una finestra blu di Windows, seleziona **Ulteriori informazioni**, poi **Esegui comunque**. L’avviso riguarda i programmi scaricati da poche persone.
3. Scegli i moduli che vuoi su questo PC.
4. Decidi se ApexIsland può aggiornarsi automaticamente e ogni quanto deve controllare.
5. Seleziona **Installa**.

<img src="images/setup-modules.png" width="720" alt="L’installatore con i cinque moduli: Notch, Dock, Telefono, Telemetria e Server, ognuno con la sua casella">

### Completare l’installazione

Alla fine ApexIsland elenca le cose che puoi fare soltanto tu. Se chiudi la finestra, le ritrovi in **Impostazioni**, **Moduli**.

<img src="images/setup-todo.png" width="720" alt="L’elenco delle cose da fare dopo l’installazione: abbinare il telefono, creare l’accesso alla dashboard, collegare il PC al Server, attivare temperature e FPS">

| Voce | Compare con | Che cosa devi fare |
|---|---|---|
| Installa l’app sul telefono | Telefono | [Capitolo 9](#9-telefono) |
| Crea il tuo accesso alla dashboard | Server | Seleziona **Apri la dashboard**, subito e dal tuo PC. Il primo browser che entra ne diventa il proprietario. |
| Collega il PC al Server | Telemetria | [Capitolo 8](#8-collegare-un-pc-al-server) |
| Temperature e FPS | Telemetria | [Capitolo 5](#5-telemetria-temperature-carico-e-fps) |
| Notifiche di Windows nel notch | Notch | [Capitolo 3](#ricevere-le-notifiche-di-windows) |

### Aprire le Impostazioni

Fai clic con il tasto destro sull’icona di ApexIsland vicino all’orologio, poi scegli **Impostazioni**. Le modifiche si applicano subito. In alto a sinistra puoi cercare una voce per nome.

### Cambiare tema

Un tema cambia l’aspetto di tutta l’app: notch, dock, widget, finestre e avvisi. Ce ne sono due: **ApexIsland**, quello iniziale, e **Cyberpunk**.

1. Apri **Impostazioni**, **Tema**.
2. Seleziona un tema per vederlo da vicino. Quello in uso non cambia.
3. Per confrontarli, scegli **Adesso** oppure **Con Cyberpunk** in alto.
4. Se ti piace, seleziona **Usa questo tema**. Non serve riavviare.

Per tornare indietro seleziona **Annulla modifica**, oppure apri il tema di prima e seleziona **Usa questo tema**.

<img src="images/settings-theme.png" width="720" alt="La pagina Tema delle Impostazioni, con un’anteprima per ogni tema">

Il tema ApexIsland ha due opzioni in più. Le trovi aprendolo:

| Voce | Che cosa cambia |
|---|---|
| **Colore di accento** | Pulsanti, interruttori e numeri delle notifiche: **Blu**, **Indaco**, **Ambra** o **Mono** |
| **Materiale** | Lo sfondo di notch, dock e finestre: **Ossidiana**, **Grafite**, **Acrilico** o **Vetro liquido** |

Con Cyberpunk il notch si apre con un lampo al neon. Il lampo non compare in Desktop remoto, sopra un gioco a schermo intero o se riduci le animazioni.

---

## 3. Notch

<img src="images/notch-music.webp" width="640" alt="Il notch aperto sulla musica: copertina, controlli, avanzamento e testo del brano">

Ferma il mouse sul notch per allargarlo. Fai clic per aprirlo del tutto.

### Scegliere aspetto e schermo

Apri **Impostazioni**, **Notch**. In alto scegli **Tutti gli schermi** oppure un solo monitor, poi modifica le voci sotto.

| Voce | Che cosa cambia |
|---|---|
| **Mostra il notch** | Lo mostra o lo nasconde, anche su un solo monitor |
| **Forma** | **Notch**, attaccato al bordo, oppure **Isola**, staccata |
| **Dimensioni** | Dall’85% al 150% |
| **Con un’app a schermo intero** | **Striscia dati**, **Nascondi** o **Resta visibile** |
| **Ritardo di apertura** | Per quanto tempo il mouse deve restare fermo sul notch |

<img src="images/settings-notch.png" width="720" alt="La pagina Notch delle Impostazioni, con la scelta dello schermo e l’anteprima">

### Scegliere le schede

Apri **Impostazioni**, **Strumenti**, e disattiva quello che non usi. Le schede disattivate scompaiono dal notch.

| Voce | A che cosa serve |
|---|---|
| **Area file** | Trascini un file sul notch: lo riprendi quando vuoi, oppure lo invii al telefono |
| **Appunti** | Ritrovi gli ultimi testi, link e immagini copiati |
| **Avvio rapido** | Apri le tue app, catturi o registri lo schermo |
| **Browser** | Apri una pagina web sotto il notch |

<img src="images/settings-tools.png" width="720" alt="La pagina Strumenti, con un interruttore per ogni scheda del notch">

### Configurare la musica

Apri **Impostazioni**, **Musica e audio**.

1. Lascia attivo **Brano in riproduzione**. Funziona con Spotify, con il browser e con gli altri lettori.
2. Se vuoi il testo del brano, attiva **Testi sincronizzati**.
3. In **Barra del brano** scegli **Semplice**, **Onda** o **Pixel**.

Nella stessa pagina trovi gli avvisi di volume e batteria, il comando per silenziare il microfono e i controlli rapidi.

<img src="images/settings-music.png" width="720" alt="La pagina Musica e audio, con la barra del brano impostata su Onda">

### Ricevere le notifiche di Windows

Per ora Windows permette ad ApexIsland di leggere le notifiche soltanto se la Modalità sviluppatore è attiva.

1. Nelle Impostazioni di Windows cerca **Modalità sviluppatore** e attivala.
2. In ApexIsland apri **Impostazioni**, **Notifiche**.
3. Attiva **Leggi le notifiche di Windows**.
4. Accanto a **Collegamento** seleziona **Attiva** e conferma la richiesta di Windows.
5. Seleziona **Riavvia ora**: il notch si riavvia e comincia a riceverle.
6. In **App importanti** scegli le app di cui vuoi vedere l’icona accanto al notch.
7. Per controllare, seleziona **Prova**.

> [!NOTE]
> La Modalità sviluppatore consente anche di installare app che non arrivano dal Microsoft Store. Se preferisci lasciarla disattivata, il resto di ApexIsland funziona lo stesso.

<img src="images/settings-notifications.png" width="720" alt="La pagina Notifiche, con il collegamento a Windows e le app importanti">

### Aggiungere i widget e il meteo

1. Apri **Impostazioni**, **Widget**, e seleziona **Attiva i widget**.
2. In **Nel notch** scegli un widget per ognuna delle quattro posizioni.
3. In **Sul desktop** attiva quelli che vuoi, oppure trascinali sul desktop.
4. In **Città del meteo** scrivi almeno due lettere e scegli la tua città dall’elenco.

<img src="images/settings-widgets.png" width="720" alt="La pagina Widget, con le quattro posizioni nel notch">

### Collegare il calendario

ApexIsland legge un calendario da un indirizzo che finisce con `.ics`. Non può modificarlo.

1. Copia l’indirizzo dal tuo calendario. In Google Calendar apri le impostazioni del calendario e cerca **Indirizzo segreto in formato iCal**.
2. In ApexIsland apri **Impostazioni**, **Promemoria**.
3. Incolla l’indirizzo in **Indirizzo del calendario**.

<img src="images/settings-reminders.png" width="720" alt="La pagina Promemoria, con il campo per l’indirizzo del calendario">

> [!WARNING]
> Chi ha l’indirizzo segreto può leggere il tuo calendario. Non condividerlo.

### Seguire gli agenti di programmazione

Se usi Claude Code, Codex o Antigravity, il notch può avvisarti quando finiscono o fanno una domanda.

1. Apri **Impostazioni**, **Agenti**, e attiva **Mostra gli agenti**.
2. Scegli quali seguire.
3. Per Claude Code seleziona **Collega**: così il notch ti avvisa anche quando chiede un permesso.

### Usare le scorciatoie da tastiera

| Tasti | Azione |
|---|---|
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>N</kbd> | Mostra o nasconde il notch |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>M</kbd> | Disattiva o riattiva il microfono |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>B</kbd> | Apre il browser del notch |

Per cambiarle apri **Impostazioni**, **Scorciatoie**. Seleziona una combinazione, poi premi i tasti nuovi.

---

## 4. Dock

<img src="images/dock.webp" width="720" alt="Il dock con otto app, la musica, il volume, l’ora e le notifiche">

### Preparare il dock

1. Apri **Impostazioni**, **Dock**.
2. Scegli **Tutti gli schermi** oppure un solo monitor.
3. In **Posizione** scegli **Sinistra**, **In basso** o **Destra**.
4. Se vuoi le stesse app della barra di Windows, seleziona **Importa**. Sostituiscono quelle già nel dock.
5. Se vuoi usare soltanto il dock, in **Barra di Windows** scegli **Nascosta**.

Quando disattivi il dock, la barra di Windows torna al suo posto.

<img src="images/settings-dock.png" width="720" alt="La pagina Dock, con la scelta dello schermo e della posizione">

### Usare il dock

| Vuoi | Fai così |
|---|---|
| spostare un’app | Trascina la sua icona lungo il dock |
| rimuovere un’app | Trascina l’icona fuori dal dock e lasciala |
| vedere una finestra senza aprirla | Ferma il mouse sull’icona di un’app aperta |
| regolare il volume | Ruota la rotellina del mouse sopra l’altoparlante |
| richiamare il dock nascosto | Porta il mouse sul suo bordo dello schermo |

### Animare le app che apri e chiudi

Il dock mostra anche le app aperte che non hai fissato. Con un’animazione è più facile accorgersi di quando una compare o sparisce. All’inizio è disattivata.

1. Apri **Impostazioni**, **Dock**, e scorri fino a **Contenuto**.
2. In **Animazione delle app** scegli come si muove l’icona.

| Scelta | Che cosa vedi |
|---|---|
| **Nessuna** | L’icona compare e sparisce subito |
| **Dal bordo** | L’icona entra dal bordo dello schermo ed esce dalla stessa parte |
| **Sul posto** | L’icona cresce dove si trova, e si rimpicciolisce quando chiudi l’app |

Le app fissate restano sempre nel dock, quindi non si muovono. Se **Riduci le animazioni** è attivo, vale **Nessuna**.

---

## 5. Telemetria: temperature, carico e FPS

Carico e memoria funzionano subito. Per temperature e FPS serve MSI Afterburner, un programma gratuito.

1. Scarica Afterburner dal [sito di MSI](https://www.msi.com/Landing/afterburner/graphics-cards) e installalo.
2. Durante l’installazione lascia selezionato anche **RivaTuner Statistics Server**: senza, gli FPS non arrivano.
3. Tieni aperti entrambi i programmi mentre giochi.

### Scegliere i dati da vedere in gioco

<img src="images/notch-in-game.webp" width="640" alt="In gioco il notch è una riga: 144 FPS, GPU 71 gradi, CPU 68 gradi, memoria 21,4 GB">

1. Apri **Impostazioni**, **Notch**. In **Con un’app a schermo intero** scegli **Striscia dati**.
2. Apri **Impostazioni**, **Giochi**, e scegli lo **Stile**.
3. In **Dati visibili** scegli tra orologio, FPS, GPU, CPU, RAM e rete.
4. Per GPU e CPU scegli **Temperatura**, **Utilizzo** o entrambi.

**Se usi G-Sync** e il gioco è in finestra senza bordi, al passaggio 1 scegli **Nascondi**. La striscia dati è una finestra sopra il gioco, e con le schede NVIDIA può impedire a G-Sync di seguire gli FPS.

<img src="images/settings-games.png" width="720" alt="La pagina Giochi, con lo stile della striscia e i dati visibili">

### Ricevere un avviso quando il PC scalda

Nella pagina **Giochi** attiva **Incidenti e processi**. Il notch ti avvisa e mostra i programmi più pesanti. Per cambiare le soglie serve la dashboard, nel [capitolo 10](#cambiare-le-soglie-degli-incidenti).

---

## 6. Server su Windows

Scegli questa strada se hai un solo PC, oppure se quel PC resta quasi sempre acceso.

1. Attiva il modulo **Server** durante l’installazione, oppure da **Impostazioni**, **Moduli**.
2. Apri subito la dashboard dallo stesso PC. Il primo browser che entra ne diventa il proprietario, e hai 15 minuti di tempo.
3. Collega il PC, come spiegato nel [capitolo 8](#8-collegare-un-pc-al-server).

### Aprire la dashboard da altri dispositivi

All’inizio il Server risponde soltanto al suo PC. Per usarlo da un tablet, da un altro computer o dal display, attiva la rete di casa.

1. Nella dashboard apri **Dispositivi**.
2. Accanto a **Rete di casa** seleziona **Attiva**.
3. Conferma nella finestra di Windows, che si chiama «Shell comandi di rete». Qui serve un amministratore.
4. Copia l’indirizzo che compare e aprilo sull’altro dispositivo.
5. Sul PC seleziona **Aggiungi un telefono o un browser**.
6. Scrivi sull’altro dispositivo il codice di otto caratteri.

Se il PC si collega a una rete diversa, per esempio in un bar, il Server torna a rispondere solo al PC stesso.

---

## 7. Server su Linux, Raspberry Pi o NAS

Scegli questa strada se hai più PC, oppure un computer sempre acceso.

**Prima di cominciare:** serve un sistema a 64 bit (arm64 o x86-64) con Docker e il componente compose. Se non hai Docker, su Linux e Raspberry Pi installalo con questo comando:

```sh
curl -fsSL https://get.docker.com | sudo sh
```

Hai due modi. Il primo fa tutto automaticamente e può tenere aggiornato il Server. Il secondo è adatto a Portainer, ai NAS e a chi usa già Docker Compose.

### Modo A: un comando

1. Sul computer che ospiterà il Server esegui:

   ```sh
   curl -fsSL https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/install.sh | sudo sh
   ```

2. Rispondi alla domanda sugli aggiornamenti automatici.
3. Entro 15 minuti apri nel browser l’indirizzo che compare alla fine. Il primo che entra ne diventa il proprietario.
4. Nel router riserva quell’indirizzo al computer. Se cambia, PC e telefoni non trovano più il Server.

Se le porte 80 e 443 sono già occupate, l’installatore ne prova altre e l’indirizzo finale lo mostra. Per sceglierle tu:

```sh
curl -fsSL https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/install.sh | sudo sh -s -- install --http-port 8080 --https-port 8443
```

<details>
<summary><b>Tutti i comandi e le opzioni</b></summary>

| Comando | Che cosa fa |
|---|---|
| `sudo apexisland-server install` | Cambia porte, indirizzo o aggiornamenti |
| `sudo apexisland-server update` | Cerca una versione nuova e la installa |
| `sudo apexisland-server reset-owner` | Riapre la prima configurazione per 15 minuti, se nessuno è più amministratore |
| `sudo apexisland-server remove` | Disinstalla il Server e conserva i dati |
| `sudo apexisland-server remove --purge` | Disinstalla il Server ed elimina i dati per sempre |
| `sudo apexisland-server help` | Elenca tutti i comandi |

| Opzione di `install` | Che cosa fa |
|---|---|
| `--http-port 8080 --https-port 8443` | Usa porte diverse da 80 e 443 |
| `--address http://192.168.1.20/` | Usa questo indirizzo al posto di quello trovato |
| `--updates daily`, `weekly` o `monthly` | Si aggiorna automaticamente, con questa frequenza |
| `--updates notify` | Non si aggiorna, ma te lo dice nella dashboard |
| `--updates never` | Non controlla mai |
| `--yes` | Non fa domande |

</details>

### Modo B: Docker Compose, Portainer o NAS

1. Crea una cartella, per esempio `apexisland`, e scarica dentro [compose.yaml](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/compose.yaml). Non serve modificarlo.
2. Trova l’indirizzo del computer nella rete di casa. Su Linux esegui questo comando e prendi il primo, che di solito comincia con `192.168.`:

   ```sh
   hostname -I
   ```

3. Nella stessa cartella crea un file di testo che si chiama `.env`, con il punto davanti. Scrivi dentro l’indirizzo:

   ```ini
   APEXISLAND_PUBLIC_URL=http://192.168.1.20/
   ```

4. Avvia il Server:

   ```sh
   docker compose up -d
   ```

5. Entro 15 minuti apri quell’indirizzo nel browser. Il primo che entra ne diventa il proprietario.
6. Nel router riserva quell’indirizzo al computer.

**In Portainer** crea uno stack, incolla il contenuto di `compose.yaml` e aggiungi gli stessi valori in **Environment variables**. Il file `.env` non serve.

#### Che cosa puoi scrivere in `.env`

Solo la prima riga è obbligatoria.

| Nome | Valore di base | A che cosa serve |
|---|---|---|
| `APEXISLAND_PUBLIC_URL` | nessuno | L’indirizzo con cui PC, telefoni e display raggiungono il Server |
| `APEXISLAND_HTTP_PORT` | `80` | La porta per browser e display |
| `APEXISLAND_HTTPS_PORT` | `443` | La porta cifrata per l’app del telefono |
| `APEXISLAND_TIME_ZONE` | `Europe/Rome` | Il fuso orario |
| `APEXISLAND_UPDATE_CHECK` | `weekly` | Ogni quanto cercare versioni nuove: `daily`, `weekly`, `monthly` o `never` |

Se cambi la prima porta, scrivila anche nell’indirizzo:

```ini
APEXISLAND_PUBLIC_URL=http://192.168.1.20:8080/
APEXISLAND_HTTP_PORT=8080
APEXISLAND_HTTPS_PORT=8443
```

> [!IMPORTANT]
> In `APEXISLAND_PUBLIC_URL` non scrivere `localhost`, `127.0.0.1` o un indirizzo interno di Docker, che di solito comincia con `172.`. Gli altri dispositivi non lo raggiungerebbero.

#### Comandi utili

Eseguili nella cartella che contiene `compose.yaml`.

| Comando | Che cosa fa |
|---|---|
| `docker compose ps` | Mostra se il Server è in funzione |
| `docker compose logs -f` | Mostra i messaggi del Server |
| `docker compose restart server` | Riavvia il Server |
| `docker compose down` | Lo ferma e conserva i dati |
| `docker compose down -v` | Lo ferma ed **elimina i dati per sempre** |

### Aprire il firewall

Se sul computer è attivo `ufw`, esegui questo comando. Serve ai PC e ai display per trovare il Server da soli:

```sh
sudo ufw allow 47321/udp
```

> [!CAUTION]
> Non aprire le porte del Server su internet. Per usarlo fuori casa collegati con la VPN della tua rete.

---

## 8. Collegare un PC al Server

Ripeti questi passaggi su ogni PC di cui vuoi vedere i dati.

1. Installa ApexIsland sul PC e scegli il modulo **Telemetria**.
2. Se il Server è su un altro computer, lascia disattivato il modulo **Server**. L’installatore cerca quello che hai in casa.
3. Alla fine, accanto a **Collega il PC al Server**, seleziona **Collega**. Si apre la dashboard, e in un angolo dello schermo compare un codice.
4. Se la dashboard chiede di accedere, usa un browser già abbinato oppure inserisci un codice.
5. Controlla che nella dashboard ci sia lo stesso codice, poi seleziona **Aggiungi**. Se è diverso, seleziona **Rifiuta**.

Dopo pochi secondi il PC compare nella pagina **Adesso** della dashboard.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dashboard-game-dark.webp">
  <img src="images/dashboard-game-light.webp" width="720" alt="La dashboard durante un gioco, con i grafici di temperatura e FPS">
</picture>

---

## 9. Telefono

Serve un telefono con Android 7 o versioni successive, collegato alla stessa rete del PC. Sul PC deve essere attivo il modulo **Telefono**.

1. Sul telefono scarica [ApexIsland.apk](https://github.com/RosarioCampagna/ApexIsland/releases/latest/download/ApexIsland.apk) e aprilo.
2. Android chiede di consentire le installazioni da questa origine: accetta e continua.
3. Sul PC apri la scheda **Telefono** del notch. Senza notch, fai clic con il tasto destro sull’icona vicino all’orologio e scegli **Telefono, file e appunti**.
4. Seleziona **Mostra il codice**.
5. Se Windows chiede il permesso per la rete, seleziona **Consenti**.
6. Nell’app tocca **Inquadra il codice** e punta la fotocamera sullo schermo del PC.

Se il PC è già collegato a un Server, lo stesso codice abilita anche temperature e incidenti. Per questo conviene [collegare prima il PC](#8-collegare-un-pc-al-server).

<p>
  <img src="images/phone-overview.webp" width="240" alt="La scheda Panoramica dell’app, con FPS, temperature, memoria e rete">
  <img src="images/phone-deck.webp" width="240" alt="La scheda Comandi dell’app: trackpad, brano in ascolto e quattro pulsanti">
</p>

**Con più PC** inquadra il codice di ognuno, poi passa dall’uno all’altro dall’app.

**Fuori casa** l’app funziona attraverso la VPN della tua rete, se ne hai una.

**Per scollegare un telefono** apri **Telefono** sul PC e seleziona **Scollega**. La sua chiave smette di funzionare, e per riusarlo serve un nuovo QR.

---

## 10. Configurare la dashboard

### Aggiungere altri dispositivi

Apri **Dispositivi** e scegli che cosa aggiungere. Per un display segui il [capitolo 11](#11-display-da-scrivania). Per ogni browser o telefono puoi decidere il livello:

| Livello | Che cosa può fare |
|---|---|
| **Amministratore** | Tutto, anche aggiungere, rinominare e rimuovere i dispositivi |
| **Utente** | Vedere i dati, segnare un incidente come letto, usare **Analizza** e salvare le pagine del display |
| **Solo lettura degli incidenti** | Vedere i dati e segnare un incidente come letto |

<img src="images/dashboard-add-device.png" width="480" alt="Il riquadro Aggiungi un dispositivo: un PC, un telefono o un browser, un display">

### Cambiare le soglie degli incidenti

ApexIsland apre un incidente quando un valore resta sopra la soglia per il tempo che hai scelto.

1. Apri **Impostazioni**, **Incidenti**.
2. Scegli il PC.
3. Modifica **Soglia**, **Rientro** e **Durata**. Il rientro è il valore sotto il quale l’incidente finisce.
4. Se un programma impegna il PC per motivi che conosci già, aggiungilo ai **Processi attesi**.
5. Seleziona **Salva**.

All’inizio GPU e CPU hanno la soglia a 85 °C, il rientro a 80 °C e la durata di 30 secondi.

<img src="images/dashboard-thresholds.png" width="720" alt="Le soglie di GPU e CPU nella dashboard">

### Ricevere messaggi su Telegram

Telegram ti avvisa quando un PC smette di rispondere e ti invia il risultato di ogni analisi.

1. In Telegram scrivi a [@BotFather](https://t.me/BotFather), crea un bot e copia il token.
2. Apri la chat con il tuo bot e inviagli un messaggio. Finché non lo fai, non può scriverti.
3. Chiedi a [@userinfobot](https://t.me/userinfobot) il numero della tua chat.
4. Nella dashboard apri **Impostazioni**, **Telegram**, e attiva **Invia messaggi su Telegram**.
5. Accanto a **Token del bot** seleziona **Imposta** e incolla il token. In **Chat** scrivi il numero.
6. Seleziona **Salva**, poi **Invia messaggio di prova**.

<img src="images/dashboard-telegram.png" width="720" alt="La pagina Telegram, con il token del bot e il numero della chat">

### Far analizzare gli incidenti

Il Server può inviare il riassunto di un incidente a un servizio di intelligenza artificiale e conservare la risposta. Funziona con ogni servizio compatibile con OpenAI, anche con un modello su un computer di casa, per esempio con llama.cpp.

1. Apri **Impostazioni**, **Analisi con IA**.
2. In **Indirizzo del server** scrivi l’indirizzo del servizio, per esempio `http://192.168.1.20:8080`.
3. Accanto a **Chiave** seleziona **Imposta** e incolla la chiave del servizio. Se il tuo servizio non la chiede, scrivi una parola qualsiasi: senza chiave l’analisi resta disattivata.
4. In **Modello** scrivi il nome del modello. Se lo lasci vuoto, il Server usa il primo disponibile.
5. Seleziona **Salva**, poi **Prova l’IA**.

<img src="images/dashboard-ai.png" width="720" alt="La pagina Analisi con IA, con indirizzo, chiave e modello">

Da quel momento, in ogni incidente trovi il pulsante **Analizza**. Se non configuri niente, nessun dato viene inviato.

<img src="images/dashboard-incident.png" width="720" alt="Un incidente nella dashboard, con il grafico, i processi e il pulsante Analizza">

### Salvare una copia

1. Apri **Impostazioni**, **Backup**, e scarica il file `.zip`.
2. Conservalo su un altro computer: serve per reinstallare il Server o tornare indietro.

Il file contiene dispositivi, incidenti, pagine dei display e impostazioni. La chiave dell’IA e il token di Telegram restano fuori, a meno che tu non scelga di includerli.

---

## 11. Display da scrivania

<p>
  <img src="images/display-game.webp" width="340" alt="La pagina Gioco del display: 144 FPS, GPU 74 gradi, CPU 66 gradi">
  <img src="images/display-desktop.webp" width="340" alt="La pagina Desktop del display, con le temperature degli ultimi 15 minuti">
</p>

### Che cosa serve

- una scheda ESP32-C3 DevKit
- uno schermo tattile da 3,5 pollici per Raspberry Pi, 480 × 320, con la scritta «3.5inch RPi Display». Gli schermi di questo tipo si trovano anche con il nome MPI3501
- un cavo USB che trasmetta anche i dati, perché alcuni servono solo a caricare
- Chrome o Edge
- un PC già collegato al Server. Se il Server è su Windows, attiva prima la [rete di casa](#aprire-la-dashboard-da-altri-dispositivi)

Questa è la combinazione che abbiamo provato. Il programma propone anche altre schede ESP32, che non abbiamo ancora verificato.

Prima di comprare lo schermo, controlla che il suo controller sia un ILI9486 e che quello del tocco sia un XPT2046. Altri modelli hanno lo stesso connettore ma un controller diverso, e potrebbero non funzionare.

### Collegare i fili

Questo schermo nasce per infilarsi sopra un Raspberry Pi, che qui non serve: con i fili colleghi il suo connettore da 26 pin alla scheda ESP32.

I pin hanno gli stessi numeri di quelli del Raspberry Pi, che trovi nello [schema dei pin del Raspberry Pi](https://pinout.xyz/). Se guardi il connettore dal lato dei fori, lo schema è a specchio.

> [!WARNING]
> Lo schermo funziona a 5 V, ma i segnali sono a 3,3 V. Non portare mai 5 V su un pin dei dati. Lascia liberi i pin che non sono nella tabella. Collega i fili con il cavo USB staccato.

| Pin del display | Segnale | Pin della scheda |
|---|---|---|
| 2 e 4 | Alimentazione | 5V |
| 6, 9, 14, 20, 25 | Massa | G |
| 23 | SCLK | GPIO4 |
| 19 | MOSI | GPIO6 |
| 21 | MISO, solo per il tocco | GPIO5 |
| 24 | LCD_CS | GPIO7 |
| 18 | LCD_RS | GPIO3 |
| 22 | RESET | GPIO1 |
| 26 | TP_CS, solo per il tocco | GPIO10 |

### Installare il firmware

1. Collega il display al PC con il cavo USB.
2. Dal menu Start apri **Installa un display**.
3. Seleziona **Riconosci il display** e scegli la porta. Di solito si chiama «USB-SERIAL CH340» o «CP210x».
4. Controlla che cosa c’è sulla scheda. Se è quella sbagliata, chiudi la finestra: finora non è stato scritto niente.
5. Seleziona **Installa ApexIsland** e conferma. Con un chip ESP32 devi anche scegliere la scheda, perché più modelli usano lo stesso chip.
6. Scegli la rete Wi-Fi e scrivi la password. Il display usa soltanto le reti a 2,4 GHz.
7. Nella dashboard apri **Dispositivi** e confronta il codice con quello sul display.
8. Se sono uguali, seleziona **Accetta**.

L’installazione elimina i dati del Wi-Fi e l’abbinamento. Per aggiornare un display che funziona già, usa la dashboard. Per cambiare solo la rete, ripeti i passi da 1 a 3 e seleziona **Cambia rete Wi-Fi**.

### Cambiare le pagine del display

Nella dashboard apri **Dispositivi**, poi seleziona **Editor del display**.

---

## 12. Sfondi animati

Il modulo **Sfondi** mostra un video o una pagina web dietro le icone del desktop. All’inizio è disattivato.

1. Apri **Impostazioni**, **Moduli**, e attiva **Sfondi**.
2. Apri la pagina **Sfondi**.
3. Se hai più schermi, in **Disposizione** scegli **Uno per schermo**, **Uguale su tutti** o **Esteso**.
4. Nell’anteprima seleziona uno schermo e indica un video, una pagina web salvata sul PC o lo zip di uno sfondo. Per cambiare lo sfondo, seleziona di nuovo lo schermo. Per rimuoverlo, usa il cestino.

<img src="images/settings-wallpaper.png" width="720" alt="La pagina Sfondi: due schermi da selezionare, ognuno con il suo video, e la disposizione">

Se hai scaricato uno sfondo in uno zip, non serve estrarlo. ApexIsland ne conserva il contenuto, quindi dopo averlo scelto puoi eliminare lo zip.

La riproduzione è sempre senza audio, e nelle pagine web il mouse non ha effetto.

> [!NOTE]
> Una pagina web può collegarsi a internet. Usa soltanto quelle di cui ti fidi.

### Ridurre i consumi

Uno sfondo coperto dalle finestre si ferma sempre. Queste opzioni sono già attive:

| Opzione | A che cosa serve |
|---|---|
| **Video alla risoluzione dello schermo** | Se un video è più grande dello schermo, ne viene creata una copia della misura giusta. L’originale non cambia |
| **Pausa con un’app a schermo intero** | Durante un gioco o un film si fermano gli sfondi di tutti gli schermi |
| **Pausa a batteria** | Compare sui portatili. Lo sfondo riprende quando colleghi l’alimentatore |

### Passare da Lively Wallpaper

I due programmi non possono mostrare lo sfondo insieme. Finché Lively Wallpaper è aperto, gli sfondi di ApexIsland restano disattivati.

1. Nella pagina **Sfondi** seleziona **Importa**. In Lively Wallpaper non cambia niente.
2. Chiudi Lively Wallpaper. Gli sfondi di ApexIsland si attivano da soli.
3. Se Lively Wallpaper si apre insieme a Windows, disattiva quell’opzione nelle sue impostazioni.

---

## 13. Aggiornare

| Che cosa | Come |
|---|---|
| ApexIsland su Windows | **Impostazioni**, **Aggiornamenti**. Attiva **Aggiornamento automatico** e scegli ogni quanto controllare. |
| App del telefono | L’app ti propone la versione nuova quando la apri |
| Server con `install.sh` | Da solo, se l’hai scelto. Altrimenti `sudo apexisland-server update` |
| Server con Docker Compose | `docker compose pull`, poi `docker compose up -d` |
| Display | Nella dashboard apri **Dispositivi** e seleziona **Aggiorna** sotto il nome del display. Leggi la domanda che compare e conferma con **Aggiorna il display** |

Tutti i moduli su Windows si aggiornano insieme. Se la versione nuova non parte, ApexIsland rimette quella di prima.

Il Server su Linux e Docker ha un numero di versione suo e si aggiorna solo quando cambia, quindi può essere diverso da quello di ApexIsland su Windows.

---

## 14. Disinstallare

**Un solo modulo:** apri **Impostazioni**, **Moduli**, e disattivalo.

**Tutto ApexIsland:**

1. Nelle Impostazioni di Windows apri l’elenco delle app installate e cerca ApexIsland.
2. Seleziona **Disinstalla**.
3. Scegli se conservare le impostazioni e i dati del Server. Se non li conservi, vengono eliminati per sempre.

La barra di Windows torna al suo posto. I file ricevuti dal telefono restano nella cartella Download.

**Il Server su Linux:** `sudo apexisland-server remove`, oppure `docker compose down` se hai usato Docker Compose.

---

## 15. Risolvere i problemi

<details>
<summary><b>Temperature e FPS non compaiono</b></summary>

Controlla che MSI Afterburner e RivaTuner siano aperti. Gli FPS compaiono solo mentre un gioco è in esecuzione.
</details>

<details>
<summary><b>La barra di Windows non torna visibile</b></summary>

Apri **Impostazioni**, **Dock**. In fondo alla pagina seleziona **Ripristina**.
</details>

<details>
<summary><b>Non vedo più il notch</b></summary>

Premi <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>N</kbd>. Se non torna, apri **Impostazioni** dall’icona vicino all’orologio, poi **Notch**, e attiva **Mostra il notch**.
</details>

<details>
<summary><b>Il telefono non trova il PC</b></summary>

Controlla che siano sulla stessa rete e che il modulo Telefono sia attivo. Alcune reti per gli ospiti impediscono ai dispositivi di comunicare: usa quella principale.
</details>

<details>
<summary><b>La prima configurazione della dashboard è scaduta</b></summary>

I 15 minuti ripartono quando riavvii il Server, e i dati restano.

- **Windows:** disattiva e riattiva il modulo Server da **Impostazioni**, **Moduli**.
- **Linux con `install.sh`:** `sudo docker restart apexisland`
- **Docker Compose:** `docker compose restart server`
</details>

<details>
<summary><b>Nessun browser è più amministratore</b></summary>

- **Linux con `install.sh`:** `sudo apexisland-server reset-owner`
- **Docker Compose:** esegui i due comandi qui sotto.

```sh
docker compose exec server touch /data/reset-owner
docker compose restart server
```

Poi apri la dashboard entro 15 minuti.
</details>

<details>
<summary><b>Il Server su Linux non parte</b></summary>

Se una porta è occupata, scegline un’altra come spiegato nel [capitolo 7](#7-server-su-linux-raspberry-pi-o-nas). Per leggere il motivo usa `sudo docker logs apexisland`.
</details>

<details>
<summary><b>PC e display non trovano il Server</b></summary>

Controlla che l’indirizzo del Server non sia cambiato e riservalo nel router. Se usi `ufw`, [apri la porta 47321](#aprire-il-firewall).
</details>

<details>
<summary><b>Il display non si lascia installare</b></summary>

Tieni premuto il tasto **BOOT** della scheda mentre selezioni **Installa ApexIsland**. Rilascialo quando comincia la scrittura. Se l’elenco delle porte è vuoto, manca il driver del convertitore USB, CH340 o CP210x.
</details>

<details>
<summary><b>Il display non si collega al Wi-Fi</b></summary>

Il display vede soltanto le reti a 2,4 GHz. Se il router trasmette solo a 5 GHz, attiva anche l’altra banda.
</details>
