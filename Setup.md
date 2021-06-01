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
    - Make sure that configuration file is accessible and fill right fields with username and password (if necessary). 
8. Click on "Configura". If network does not disappear in some minutes reboot Rasperry board. non scompare dopo qualche minuto, riavviare il Raspberry.
9. Connect to network in which Raspberry is connected.
10. Search Raspberry IP. You can find it through terminal by using `nmap -p 22 192.168.1.0/24`. Pay attention to IP third number: it can vary depending on related network (that is instead of 192.168.**1** it can be 192.168.**2** or 192.168.**0** etc...)
    - If, after 5-10 minutes, is not found, make sure that Raspberry did not generate `zanzocam-setup` network again. In that case, it means that WiFi data are wrong and it wasn't able to connect. Repeat Point [Point 5](# Setup ZANZOCAM) .
11. Una volta trovato l'IP del Raspberry, aprire con il browser la pagina `http://IP-DEL-RASPBERRY` (sostituisci con l'IP del Raspberry)
12. Cliccare su Scatta per scattare una foto di prova. Se tutto va bene, il server ricevera' la prima foto e i primi log, e da quel momento in poi il sistema procedera' in maniera autonoma. Da qui in avanti l'unico modo per configurare il Raspberry e' modificando il file di configurazione presente sul server.