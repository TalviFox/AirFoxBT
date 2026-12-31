# Privacy Policy — AirFoxBT

**Effective Date:** December 31, 2026  
**Publisher:** FoxDen Software

AirFoxBT is a local-only Windows utility. **FoxDen Software does not collect, store, transmit, or sell any personal data or telemetry.**

## 1. Data Observed Locally
AirFoxBT passively listens to unencrypted, broadcast Bluetooth Low Energy (BLE) advertisement packets (such as sensor frames, device MAC addresses, RSSI, and broadcast payloads) via the local Windows Bluetooth stack. It does not pair with, connect to, or interrogate devices.

## 2. Local Persistence & Logging
- Configuration settings and optional operational/crash logs are stored strictly on your local machine inside your user profile directory.
- No observed BLE data or logs are ever sent to FoxDen Software or any external cloud service.

## 3. Data Transmission & Sharing
- Decoded or raw frames are transmitted **only** over local interfaces (TCP, REST, or SSE) that you explicitly enable and configure (for example, to your own local Home Assistant instance).
- Zero data is shared with FoxDen Software or third parties.

## 4. Retention & Deletion
- Broadcast telemetry is held transiently in memory for live forwarding unless you enable local logging.
- You can delete all locally persisted configuration and log files at any time by removing the application's local data directory or uninstalling AirFoxBT.

## 5. User Controls
- You control whether AirFoxBT runs, which local interfaces/ports are enabled, whether access is restricted to loopback (`127.0.0.1`) or LAN, and whether diagnostic logging is kept.

## 6. Security Practices
- AirFoxBT runs strictly in standard user mode without kernel drivers and makes no outbound telemetry connections.
- Local API bindings should be kept on localhost or a trusted private network.

## 7. Contact
Questions or issues can be reported at: https://github.com/TalviFox/AirFoxBT/issues
