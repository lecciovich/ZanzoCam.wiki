ZANZOCAM e' un software per webcam remote pensato per Raspberry Pi. Scatta foto a intervalli regolabili e le carica su un server o su una cartella FTP specificata dall'utente.

E' pensato per funzionare in ambienti di difficile accesso.

### Richiede:
- Un server con IP pubblico o dominio dove caricare le foto e i logs di esecuzione (HTTP con PHP5+ o FTP)
- Un Rapsberry Pi connesso a Internet.

### NON richiede:
- IP pubblico/statico per il Raspberry Pi
- VPN
- Server "attivo" (una cartella FTP e' sufficiente)

### Supporta:
- Semplici modifiche alla foto (aggiunta testo e/o loghi, aggiunta data e ora)
- Connessione Ethernet o WiFi o 3G
- Qualunque scheda che supporta Raspberry Pi OS e webcam compatibile con `picamera`.
- Intervalli orari configurabili via cron

### NON supporta:
- Video
- Accesso diretto (la configurazione remota e' possibile, ma asincrona)
- Strategie di upload diverse da HTTP o FTP (niente Dropbox o Google Drive).

### Altre features FUTURE (NON IMPLEMENTATE!)

- Non scattare di notte
- Upload "differenziale" per ridurre all'osso la quantita' di dati in upload (richiedera' un server attivo o comunque post-processing)
- Pannello di controllo con statistiche varie estratte dai log
- Sistema per inviare notifiche o mail in caso di problemi
- Controllo diretto tramite SMS per la versione 3G
- Supporto altri metodi di upload (Drive, Dropbox)
