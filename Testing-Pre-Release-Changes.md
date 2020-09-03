# Testing Pre-Release Changes

This page describes how to test pre-release changes to the Desktop App.

## Current DA 

### Download

- https://tigerconnect.com/products/download/

### Configuration File

The file should be located in 
```sh
C:\Users\IEUser\AppData\Local\TigerConnect Inc\TigerConnect Desktop Messenger\Program\TigerText.exe.config
```

The following two properties need to be updated to contain the following.

- **webConsoleUrl**: https://login.tigerconnect.com/uat/app/messenger
- **defaultPage**: index.html?apiEnv=prod

## New DA 

### Download

**Windows:**<br/>
https://github.com/tigertext/web-desktop-app-qa/releases/latest/download/TigerConnect-Setup.exe

**Windows (Admin, auto-update turned off):**<br/>
https://github.com/tigertext/web-desktop-app-qa/releases/latest/download/TigerConnect-Admin-Setup.exe

### Configuration File

The file should be located in `%APPDATA%\TigerConnect\config.yaml`

The `targetUrl` property needs to be updated as follows:

```yaml
targetUrl: "https://login.tigerconnect.com/uat/app/messenger/?apiEnv=prod"
```