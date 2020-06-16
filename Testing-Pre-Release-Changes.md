# Current DA 

## Download

- https://tigerconnect.com/products/download/

## Configuration File

The file should be located in 
```sh
C:\Users\IEUser\AppData\Local\TigerConnect Inc\TigerConnect Desktop Messenger\Program\TigerText.exe.config
```

The following two properties need to be updated to contain the following.

- **webConsoleUrl**: https://login.tigerconnect.com/feature/rw-1602-imprivata-title-changes/app/messenger
- **defaultPage**: index.html?apiEnv=prod

---

# New DA 

## Download

**Windows:**<br/>
https://github.com/tigertext/web-desktop-app-qa/releases/latest/download/TigerConnect-Setup.exe

**Windows (Citrix, auto-update turned off):**<br/>
https://github.com/tigertext/web-desktop-app-qa/releases/latest/download/TigerConnect-Citrix-Setup.exe

## Configuration File

The file should be located in 
```sh
C:\Users\IEUser\AppData\Local\Programs\TigerConnect\resources\app.asar.unpacked\app\config.json
```

The following property needs to be updated to contain the following.

- **targetUrl**: https://login.tigerconnect.com/feature/rw-1602-imprivata-title-changes/app/messenger/?apiEnv=prod