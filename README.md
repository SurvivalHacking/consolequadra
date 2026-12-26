# ConsoleQuadra
Giocare in pixel art

## 📘 Descrizione

In questo video ti presento Console Quadra, un progetto open source ideato da Marco Prunca, ispirato dall'Oraquadra  2. 
Pur mantenendo la stessa filosofia, Console Quadra utilizza una piattaforma hardware leggermente potenziata che le permette di offrire funzioni 
avanzate su una matrice LED RGB 16×16 in puro pixel art style. Include orario, previsioni meteo, cronotermostato, orologi analogici e digitali, 
segnapunti, testi scorrevoli, giochi con suoni, e perfino l’interazione via web o con controller Bluetooth. Nel video ti mostro come costruirla 
passo dopo passo, spiegando ogni fase, dalla parte elettronica alla configurazione software, per poi personalizzarla come vuoi.

![IMG_7916](https://github.com/user-attachments/assets/1375530f-6408-4fbb-a370-21341af9e8ed)

Video tutorial qui: https://youtu.be/PtBYJcpI7i4 

---
## 🎛️ Materiali

* ESp32 32D: https://s.click.aliexpress.com/e/_c3zPrQhd
* USB 90° Standing bend G-M: https://s.click.aliexpress.com/e/_c38FrejD
* Sensore Gy-21: https://s.click.aliexpress.com/e/_c2JIw3x9
* Matrice LED 16x16: https://s.click.aliexpress.com/e/_c4Uqo53d
* Buzzer passivo (small): https://s.click.aliexpress.com/e/_c2RUBRFd
* Buzzer passivo (big): https://s.click.aliexpress.com/e/_c3rRNcmr
* Pulsanti 6x6x4.3mm: https://s.click.aliexpress.com/e/_c3YD3SC9
* Filamento ERYONE Galaxy Black: https://amzn.to/4rr35Zz
* Gamepad BT (opzionale): https://s.click.aliexpress.com/e/_c4cyPYh9

Il pannello LED durante le varie modalità di funzionamento potrebbe assorbire parecchio e se collegato al computer o ad un piccolo alimentatore potrebbe far resettare il dispositivo.
Si consiglia di utilizzare un alimentatore da almeno 15W
* Alimentatore 5V 25W: https://amzn.to/3QgJ4bb 

---

## ⚡️ Programmazione via WEB

https://davidegatti.altervista.org/installaEsp32.php?progetto=ConsoleQuadra

---

## 🎛️ Schema pratico di assemblaggio

![Screenshot 2026-04-01 alle 22 39 46](https://github.com/user-attachments/assets/f46885ac-e75d-4e6d-8685-7b20f7fc0c4c)

* Dispositivo da selezionare ESP32 Dev Module + Bluepad32 inserendo il link nella sezione File/Preferenze  https://raw.githubusercontent.com/ricardoquesada/esp32-arduino-lib-builder/master/bluepad32_files/package_esp32_bluepad32_index.json
* parametri da modificare nella sezione Strumenti/Partition scheme HUGE APP
* Collegare il dispositivo CONSOLE QUADRA con il WIFI e poi andare all'indirizzo 192.168.4.1 con un browser per impostare la connessione WIFI di casa vostra.
* Una volta connesso, andare all'inidirizzo IP mostrato mediante scorrimento in matrice per utilizzare il dispositivo.

---
# 📝 Revisioni

* 17/01/2026 V1.0: Versione iniziale.
* 19/01/2026 V1.1: Adattamento per ESP32-WROOM-32D (pin modificati per compatibilità)
* 04/05/2026 V1.2: Fix bug minori
* 07/06/2026 V1.3: 
- Aggiunti 2 giochi Dragon e Frogger 
- miglioramenti grafici dell interfaccia web
- Sistemazione del WIFI
- aggiunta musica in game tetris con preview
- aggiunto popup di conferma reset wifi su interfaccia web
- modificato il paddle di breakout
* 10/09/2026 V1.4: ZUMA e DRAGON: la catena di palline non si spezza più dopo un'eliminazione (la pallina nuova nasce attaccata alla coda, non più a posizione 0 fissa).

* 26/12/2026 V1.5

PROBLEMI RISOLTI
- Meteo: alcune città italiane venivano scambiate con città estere
- Meteo: temperature ora arrotondate correttamente
- Previsioni: ora mostrano il tempo prevalente del giorno, non il peggiore delle 24 ore
- Sensore interno: la lettura non blocca più il display
- Scritte scorrevoli: passo più regolare
- Scritta di avvio: la matrice non si spegne più a ogni passo
- Orologio: eliminato il ridisegno continuo con alternanza spenta

NOVITÀ
- Previsioni dei 5 giorni sulla matrice, con icone animate,temperatura massima e minima
- Menu OROLOGI: interruttori per meteo e previsioni 5 giorni, con durata regolabile per ogni giorno (2-20 secondi)
- Nuovo orologio Flip+Giorno, con cifre che si ribaltano
- Colori dei giorni personalizzabili dal menu OROLOGI
- Le nuove impostazioni restano salvate anche senza corrente
 
---
## 🧾 Licenza

Questo progetto è distribuito con licenza
**Creative Commons – Attribuzione – Non Commerciale 4.0 Internazionale (CC BY-NC 4.0)**.

Puoi condividerlo e modificarlo liberamente, **citando l’autore**
(Davide Gatti / [survivalhacking](https://github.com/survivalhacking)) e **senza scopi commerciali**.

🔗 [https://creativecommons.org/licenses/by-nc/4.0/](https://creativecommons.org/licenses/by-nc/4.0/)

