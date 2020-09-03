# Imprivata

This page describes the titles that Desktop App uses in different flows, for integration with Imprivata.

## Common Desktop App Titles

| State | Title | Description |
| --- | --- | --- |
| Log In Error | [Common Login Error Messages](#common-login-error-messages) |
| Username Screen | 'TigerConnect - Login' |
| Password Screen | 'TigerConnect - Password' |
| External Redirect | 'TigerConnect - External Redirect' | Before user is redirected to external SSO service |
| External Login | 'TigerConnect - External Login' | When user comes back from external SSO service but before we process their credentials (login can still fail at this point) |
| Logged In | 'TigerConnect - Logging In' |
| Messages Downloaded / Roster Rendered | 'TigerConnect - Messenger' |
| Session Expired | 'TigerConnect - Session Expired' |
| Application Error | 'TigerConnect - Unknown Error' | This can occur when our application crashes & the "Something went wrong" screen is displayed |

## Common Login Error Messages

| Error Type | Error Message |
| --- | --- |
| Blank username | 'TigerConnect - Error - Invalid Username' |
| Invalid username |'TigerConnect - Error - Invalid Username' |
| Blank password | 'TigerConnect - Error - Invalid Password' |
| Invalid password | 'TigerConnect - Error - Invalid Password' |
| SAML login failed | 'TigerConnect - Error - Magic Login Failed' |
| Unknown login error | 'TigerConnect - Error - Unknown Login Error' |

## Common DA Title Flows

### Successful Normal Log In Flow

'TigerConnect' -> 'TigerConnect - Login' -> 'TigerConnect - Password' -> 'TigerConnect - Logging In' -> 'TigerConnect - Messenger'

### Successful SSO Log In Flow

'TigerConnect' -> 'TigerConnect - Login' -> 'TigerConnect - External Redirect' -> 'TigerConnect - External Login' -> 'TigerConnect - Logging In' -> 'TigerConnect - Messenger'