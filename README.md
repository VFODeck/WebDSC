# 📡 WebDSC Pro v26 — Documentazione Tecnica e Manuale Operativo

**WebDSC Pro v26** è un decodificatore autonomo per il protocollo marittimo **DSC (Digital Selective Calling)** conforme allo standard internazionale **ITU-R M.493**. È racchiuso in un singolo file HTML5/JavaScript privo di dipendenze esterne e funziona interamente in locale nel browser (Chrome, Edge, Firefox).

---

## 1. Architettura Software (Moduli Interni)

Il file `WebDSC_Pro_v26.html` è strutturato in **7 moduli funzionali**:

1. **Interfaccia Operativa & Controlli (`HTML5 / CSS3`):**
   * Pulsanti di comando immediato: `▶ Avvia Audio`, `📂 Carica Audio`, `🔊 Test Segnale DSC`, `💾 Esporta CSV`, `📄 Esporta TXT`, `🗑 Pulisci`, `🔄 Reset (F5)` e indicatore di stato (`Fermato`, `In ascolto`, `● SYNC DSC`).
   * Menu personalizzati HTML/JS compatibili con l'esecuzione locale (`file:///`) per la selezione dei canali GMDSS (con indicazione della frequenza nominale e della corrispondente frequenza di sintonia USB `-1.7 kHz`), selezione toni HF/VHF, cursore `Gain In` (`0.1x–5.0x`), **VU-Meter** digitale e filtro `Nascondi TEST`.

2. **Acquisizione Audio & Caricamento File (`Web Audio API`):**
   * Cattura l'audio dalla scheda audio/radio disattivando i filtri vocali del sistema operativo (`echoCancellation: false`, `noiseSuppression: false`, `autoGainControl: false`).
   * **Carica Audio (`📂`):** Decodifica file registrati (`.wav`, `.mp3`, `.ogg`) riproducendoli nello spettro/waterfall ed elaborandoli in modalità asincrona a blocchi per evitare rallentamenti dell'interfaccia.

3. **Motore DSP Fast-I/Q & Bit-Sliding (`class FastDSCEngine` & `DSCBitStream`):**
   * **Correlazione in Quadratura pre-calcolata:** Calcola l'energia su finestra mobile di 1 bit (`10 ms` a `100 baud`) per i toni **Mark** (`1615 Hz` HF / `1300 Hz` VHF) e **Space** (`1785 Hz` HF / `2100 Hz` VHF), pilotando i due LED di stato `MARK` (verde) e `SPACE` (rosso).
   * **Clock Recovery PLL:** Riallinea dolcemente la fase di campionamento sulle transizioni di tono.
   * **Doppio Flusso Parallelo (Normale + Invertito):** Decodifica simultaneamente sia polarità standard sia polarità invertita, agganciandosi tramite finestra scorrevole bit-per-bit alle coppie di fasatura (`125` / `104..111`).
   * **De-interleaving DX/RX & Verifica ECC:** Incrocia i simboli primari (`DX`) con quelli ripetuti (`RX`) per recuperare eventuali errori da fading/QRM e verifica il checksum `XOR` finale (`✅ OK` / `⚠️ ERR`).

4. **Parser Protocollo ITU-R M.493 & Collegamento AIS:**
   * Estrae *Format Specifier*, *Categoria*, *Telecomandi*, coordinate geografiche e orario UTC nei messaggi *Distress*.
   * **Ricerca AIS cliccabile (`🚢`):** Rende cliccabili i codici MMSI validi delle navi (9 cifre) aprendo direttamente la ricerca della scheda nave su VesselFinder.

5. **Database MMSI Permanente (`localStorage`):**
   * Carica file `.csv` / `.txt` (compatibili con gli elenchi delle stazioni costiere e navali YaDDNet) estraendo codice MMSI, nome stazione e sigla nazione, salvandoli nella memoria persistente del browser (`webdsc_mmsi_db`).

6. **Analizzatore Spettro FFT, Waterfall & Planisfero Offline:**
   * Visualizzazione simultanea dello spettro FFT con marker verticali sui toni target e cascata temporale (**Waterfall**).
   * Planisfero vettoriale autonomo con zoom e trascinamento (*pan*) per il tracciamento delle coordinate GPS ricevute.

7. **Esportazione Log (`CSV` & `TXT`):**
   * Salvataggio dei messaggi ricevuti in formato `.csv` per fogli di calcolo oppure `.txt` tabellare a larghezza fissa leggibile con qualsiasi editor di testo.

---

## 2. Guida al Collegamento Audio

### A. Collegamento Digitale via USB (Transceiver Moderni o Ricevitori SDR)
1. **Radio con porta USB integrata:** Collegare il cavo USB al PC e selezionare l'interfaccia audio della radio (es. *USB Audio CODEC*) come dispositivo di registrazione predefinito in Windows. Impostare la radio in modalità **`USB`** (o `DATA-U`) sintonizzando **1.7 kHz sotto la frequenza nominale DSC** (es. per `8414.5 kHz` sintonizzare **`8412.8 kHz` USB**). Disattivare filtri *Notch* (`DNF`) e riduttori di rumore (`NR`).
2. **Ricevitori SDR (locale o WebSDR/KiwiSDR remoto):** Impostare il demodulatore SDR su **`USB`** (`1.7 kHz` sotto la frequenza nominale, banda passante `300–2700 Hz`) e instradare l'audio verso il browser tramite **Stereo Mix** di Windows oppure un cavo audio virtuale (**VB-Cable**).

### B. Collegamento da Radio Analogiche / Senza Porta USB
1. **Cablaggio:** Collegare l'uscita audio a livello fisso della radio (**`ACC`**, **`DATA`** o **`LINE OUT`**) all'ingresso **`Line-In`** (azzurro) o **`Mic`** della scheda audio del PC. In assenza di uscite posteriori, utilizzare la presa cuffie/altoparlante mantenendo il volume della radio basso.
2. **Isolamento Galvanico:** Per evitare ronzii di massa a 50 Hz (*ground loop*) che possono disturbare i toni FSK, è consigliabile interporre un trasformatore isolatore audio `1:1` (600 Ω).
3. **Regolazione Livelli:** Tenere lo **squelch completamente aperto**, disattivare eventuali potenziamenti microfonici di Windows e regolare **Gain In** nel programma affinché il VU-Meter resti nella zona verde (`15%–40%` sul rumore di fondo, `50%–80%` durante il segnale DSC, evitando la zona rossa `CLIP!`).
