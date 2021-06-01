# Setup ZANZOCAM

## Server

The server can be configured to work through HTTP or FTP. Choose only one modality.

### HTTP Modality

WARNING: This configuration requires PHP5+.

1. Copy `remote-server` folder content in the path you want to use for photo storing.
2. Navigate to URL where was stored folder content. It should return a JSON file describing configuration file content.
3. Navigate to URL where was stored folder content and add `/configurazione.html`. ZANZOCAM configuration interface should have now been opened.
    - This is only a fancy interface: the configuration file is in text format thus can be modified directly, but it must always contain only valid JSON. If this does not hold, the webcam will refuse new configuration file and will continue in old configuration file usage until it won't succed in valid file download from server. Config file refuse is checkable from logs. If there are problems related please check them.

### FTP Modality
TODO

## Raspberry

1. Download `zanzocam.tar.gz` image.
2. Unzip the image through `tar -zxvf zanzocam.tar.gz`. You should obtain a folder containing `zanzocam.img` file.
3. Burn image on SD Card. You can do it through any dedicated software or through terminal `dd if=zanzocam.img of=/dev/sdX bs=4M status=progress oflag=sync`, substituting `/dev/sdX` with device name to overwrite (the one WITHOUT NUMBER AT THE END) and using `sudo`.
4. Insert SD card in Raspberry Pi and wait a minute.
5. After a while a wifi net called `zanzocam-setup` will be present. Connect a device with a browser to this net.
6. Open browser on page `http://10.0.0.5`
7. On opened web page, insert your wifi data and your server data on which you charged the configuration file.
    - Assicurarsi che il file di configurazione sia accessibile e inserire username e password nei rispettivi campi se necessari.
8. Cliccare su Configura. Se la rete non scompare dopo qualche minuto, riavviare il Raspberry.
9. Collegarsi alla rete dove dovrebbe collegarsi il Raspberry.
10. Cercare l'IP del Raspberry. Si puo' trovare dal terminale usando `nmap -p 22 192.168.1.0/24`. Fare attenzione al terzo numero dell'IP: esso puo' cambiare a seconda della rete (ovvero invece che 192.168.**1** puo' essere 192.168.**2** oppure 192.168.**0** etc...)
    - Se dopo 5-10 minuti non si trova, assicurarsi che non abbia generato nuovamente una rete di nome `zanzocam-setup`. In quel caso, significa che i dati del WiFi sono sbagliati e non e' riuscito a collegarsi. Ripetere il procedimento dal punto 5.
11. Una volta trovato l'IP del Raspberry, aprire con il browser la pagina `http://IP-DEL-RASPBERRY` (sostituisci con l'IP del Raspberry)
12. Cliccare su Scatta per scattare una foto di prova. Se tutto va bene, il server ricevera' la prima foto e i primi log, e da quel momento in poi il sistema procedera' in maniera autonoma. Da qui in avanti l'unico modo per configurare il Raspberry e' modificando il file di configurazione presente sul server.