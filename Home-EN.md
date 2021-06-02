ZANZOCAM is a remote webcam software designed for Raspberry Pi. It snaps pictures on settable time intervals and uploads them on a server or on a FTP folder specified by user.

It's designed to work on hardly-reachable environment.

### Required:
- **Server** with public IP o domain where system can upload photos and log execution (HTTP and PHP5+ or FTP)
- **Rapsberry Pi** with Internet connection

### NOT Required:
- Raspberry Pi's public/static IP address
- VPN
- "Active" Server (it's sufficient an FTP folder)

### Supported features:
- Easy photo modifications (Logo and/or text adding, date and time add)
- Ethernet or WiFi or 3G connection
- Every board supporting Raspberry Pi OS 
- Every webcam compatible with `picamera`.
- Configurable time intervals through cron

### NON supported:
- Video
- Direct access (remote configuration is possible, but asynchronously)
- Different Upload Strategies from HTTP and FTP (i.e. Dropbox or Google Drive not supported).

### Other features for the FUTURE (NOT YET IMPLEMENTED!)

- No night snapping
- "Differential" Upload to reduce as much as we can data size to be uploaded (it will require an active server or anyway post-processing)
- Control Panel with some statistics from logs
- A notification system or warning mail in case problems occur.
- Direct Control by SMS for 3G deployment.
- Other upload methods support (i.e. Drive, Dropbox)
