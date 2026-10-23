# Sentinel

Antifurto connesso open-hardware per veicoli, basato su ESP32.

Localizza, monitora e disattiva il tuo veicolo dallo smartphone, con tre canali di disattivazione ridondanti — rete dati, Bluetooth LE in prossimità, tag NFC — così da restare operativo anche in caso di problemi con uno dei canali.

## Perché

I sistemi antifurto commerciali sono spesso closed-source, legati ad abbonamenti ricorrenti e con un solo canale di disattivazione: se internet non c'è, resti bloccato. Sentinel è pensato come alternativa open e personalizzabile, con fallback multipli by design.

## Come funziona

- **ESP32** come cervello del sistema, sempre alimentato dalla batteria del veicolo
- **SIM7600E-H** per connettività LTE e posizione GPS/GNSS
- **Bluetooth LE** per il disarmo in prossimità dal telefono
- **NFC** (PN532 + tag NTAG 424 DNA) come canale di disarmo alternativo, con autenticazione crittografica anti-clonazione
- **MQTT** come layer di comunicazione verso un server (self-hostabile) che fa da tramite con l'app Android

## Stato del progetto

In sviluppo — prima versione limitata a localizzazione GPS e disarmo (BLE/NFC/remoto). Sirena, sensori porte e blocco accensione via relè arriveranno in una fase successiva.

## Stack

ESP32 · SIM7600E-H · Bluetooth LE · NFC (PN532, NTAG 424 DNA) · MQTT · Android
