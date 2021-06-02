# Setup ZANZOCAM

## Server

Il server puo' essere configurato per funzionare in modalita' HTTP o in modalita' FTP. Scegliere una sola delle due modalita'.

### Modalita' HTTP

ATTENZIONE: Questa configurazione richiede PHP5+.

1. Copiare il contenuto della cartella `remote-server` nella posizione dove si vuole che le foto vengano caricare.
2. Navigare alla URL dove e' stato caricato il contenuto della cartella. Il file dovrebbe ritornare il contenuto del file di configurazione in formato JSON.
3. Navigare alla URL dove e' stato caricato il contenuto della cartella e aggiungere `/configurazione.html`. Dovrebbe aprirsi l'interfaccia di configurazione di ZANZOCAM.
    - Questa interfaccia e' solo cosmetica: il file di configurazione e' in formato testo puo' essere modificato a mano, purche' contenga sempre e solo JSON valido. Se cio' non accade, la webcam rifiutera' il nuovo file di configurazione e continuera' a usare quella vecchio finche' non riuscira' a scaricare in file valido dal server. Il rifiuto del file di configurazione e' reso evidente nei log, quindi controllarli sempre in caso di problemi

### Modalita' FTP
TODO

## Raspberry

1. Scaricare l'immagine `zanzocam.tar.gz`
2. Decomprimere l'immagine con `tar -zxvf zanzocam.tar.gz`. Dovrebbe contenere un file chiamato `zanzocam.img`
3. Formattare l'immagine su una schedina SD. Si puo' fare con qualunque software dedicato oppure da terminale con `dd if=zanzocam.img of=/dev/sdX bs=4M status=progress oflag=sync`, sostituendo `/dev/sdX` con il nome del dispositivo da sovrascrivere (quello SENZA NUMERO ALLA FINE) e usando `sudo`.
4. Inserire la SD nel Raspberry Pi e aspettare qualche minuto.
5. A un certo punto si attiva una rete WiFi chiamata `zanzocam-setup`. Connettere un dispisitivo con un browser a questa rete.
6. Aprire con il browser la pagina `http://10.0.0.5`
7. Sulla pagina web che si apre, inserire i dati del tuo WiFi e i dati del server su cui hai caricato il file di configurazione.
    - Assicurarsi che il file di configurazione sia accessibile e inserire username e password nei rispettivi campi se necessari.
8. Cliccare su Configura. Se la rete non scompare dopo qualche minuto, riavviare il Raspberry.
9. Collegarsi alla rete dove dovrebbe collegarsi il Raspberry.
10. Cercare l'IP del Raspberry. Si puo' trovare dal terminale usando `nmap -p 22 192.168.1.0/24`. Fare attenzione al terzo numero dell'IP: esso puo' cambiare a seconda della rete (ovvero invece che 192.168.**1** puo' essere 192.168.**2** oppure 192.168.**0** etc...)
    - Se dopo 5-10 minuti non si trova, assicurarsi che non abbia generato nuovamente una rete di nome `zanzocam-setup`. In quel caso, significa che i dati del WiFi sono sbagliati e non e' riuscito a collegarsi. Ripetere il procedimento dal punto 5.
11. Una volta trovato l'IP del Raspberry, aprire con il browser la pagina `http://IP-DEL-RASPBERRY` (sostituisci con l'IP del Raspberry)
12. Cliccare su Scatta per scattare una foto di prova. Se tutto va bene, il server ricevera' la prima foto e i primi log, e da quel momento in poi il sistema procedera' in maniera autonoma. Da qui in avanti l'unico modo per configurare il Raspberry e' modificando il file di configurazione presente sul server.