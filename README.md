# Thermonest

Thermonest è una piattaforma web per il monitoraggio di sensori IoT e la visualizzazione dei dati in tempo reale. È un sistema IoT distribuito che acquisisce, archivia e visualizza i dati ambientali rilevati dai sensori. Questo repository contiene la tesi di laurea che descrive il progetto e la sua implementazione, non il codice sorgente dell'applicazione.

La tesi è disponibile in [PDF](thesis.pdf), mentre il sorgente LaTeX principale è [thesis.tex](thesis.tex).

## Il progetto

Il sistema rileva temperatura, umidità, pressione atmosferica e qualità dell'aria tramite sensori collegati a un Arduino Nano Matter. La dashboard consente agli utenti autenticati di visualizzare i dati in tempo reale e consultare lo storico delle rilevazioni. L'integrazione con Matter permette inoltre di visualizzare alcuni sensori nei sistemi di casa intelligente compatibili.

L'architettura del sistema è composta da tre livelli principali:

- **Livello di acquisizione:** Arduino Nano Matter raccoglie i dati dai sensori. Uno script Python valida i dati, gestisce l'autenticazione tramite Auth0 e li invia al server. In caso di disconnessione, i dati vengono salvati in un file locale e inviati automaticamente quando viene rilevata la connessione con il backend.
- **Backend:** un server sviluppato in Node.js ed Express gestisce le API REST e la comunicazione tramite WebSocket con lo script Python e il frontend. Auth0 protegge l'accesso e InfluxDB salva i dati time-series.
- **Frontend:** sviluppato in React e ospitato su Vercel, fornisce una dashboard interattiva per visualizzare i dati in tempo reale e consultare quelli storici. Comprende le pagine Dashboard, Analytics, Historical Data e Profile.

La comunicazione tra dispositivo, server e client avviene tramite HTTPS e WSS. L'accesso alle API è protetto e l'autenticazione dello script Python utilizza il Device Authorization Flow di OAuth 2.0. La tesi descrive inoltre le misure di sicurezza e l'analisi delle prestazioni del sistema.

## Tecnologie e hardware

- Arduino Nano Matter e standard Matter su rete Thread
- DHT11 per la temperatura e l'umidità, BMP180 per la pressione atmosferica e MQ135 per la qualità dell'aria
- Script Python per l'acquisizione, la validazione e l'invio dei dati
- Node.js, Express, Socket.IO e API REST per il server
- InfluxDB, database ottimizzato per i dati time-series
- React, Vite e Material UI per il frontend
- Auth0 per l'autenticazione e la protezione dell'accesso
- Render e Vercel per l'hosting

## Risultati e limiti

Il sistema è progettato per effettuare letture ogni due secondi. Durante un periodo di circa 24 ore sono state salvate in InfluxDB 43.156 misurazioni per ciascun sensore. Dai 544 campioni raccolti, il round-trip time medio è risultato di 34,7 ms; la latenza media tra la lettura dei dati dall'Arduino e la loro visualizzazione sulla dashboard è stata stimata in circa 17,4 ms. Lo storico ha una retention di 30 giorni.

Matter è stato utilizzato come alternativa alla dashboard React e testato con l'app Casa di Apple per visualizzare temperatura, umidità e qualità dell'aria. La visualizzazione della pressione tramite Matter non è supportata da HomeKit di Apple e non è stato possibile testarla. Le versioni gratuite di Render e Vercel comportano limitazioni di risorse, disponibilità e prestazioni; il backend può andare in stato di inattività dopo un periodo di inutilizzo. I risultati e gli indirizzi riportati descrivono la situazione documentata nella tesi.
