# HAM ACTIVATOR — Privacy Android

15 dicembre 2026 / 15 December 2026

## Italiano

Il titolare del trattamento è Stefano Berno. Per richieste relative ai tuoi dati, scrivi a [cbs.stefano.berno@gmail.com](mailto:cbs.stefano.berno@gmail.com).

### Server HAM Activator · referenze e verifica fotografica

HAM ACTIVATOR non richiede un account personale. Usa la posizione, se autorizzata, per individuare referenze vicine e per associare alla cattura i dati che scegli di includere. Le impostazioni e le bozze sono gestite sul dispositivo. Quando esporti, stampi, condividi o salvi un backup, la destinazione scelta riceve i dati necessari all’operazione. I backup possono comprendere le coordinate conservate nei metadati.

Il server di HAM Activator usa questi dati per gestire l’Archivio Mondiale delle referenze e verificare le catture. Il server non li usa per profilare gli utenti o per il tracciamento pubblicitario. L’archivio fotografico dell’app risiede sul dispositivo. Nelle versioni che usano la firma precedente, il servizio riceve hash e metadati della cattura e la foto resta sul dispositivo. A partire da Android 1.4, se abiliti l’invio dell’originale, per firmare una Verified Capture il servizio Cloudflare riceve il file fotografico originale, il suo hash e i metadati necessari, tra cui l’identificativo della cattura, data e ora UTC, le referenze e, se inclusi, posizione e nominativo. Il servizio calcola l’hash del file ricevuto, lo confronta con quello dichiarato dall’app e restituisce una firma. Il Worker di firma elabora l’immagine per rispondere alla richiesta, senza conservarla sul server dopo la verifica. L’app conserva sul dispositivo la cattura e il suo stato. Se manca la connessione, la cattura resta in attesa di firma e l’app può ritentare quando torna online, finché l’invio dell’originale è abilitato.

### SOS

In Android 1.4 l’app conserva sul dispositivo i contatti SOS che configuri. Il messaggio precompilato può includere posizione, orario e nominativo se disponibili. Se apri la composizione tramite SMS o WhatsApp, l’app di messaggistica riceve il testo e il destinatario necessari per preparare il messaggio. Controlla questi dati prima di confermare l’invio. Il servizio di firma fotografica non partecipa all’invio dei messaggi SOS. Puoi impostare il numero di emergenza locale. Batteria e posizione disponibili possono comparire nel testo. Confermi chiamate e invii nell’app scelta.

### Archivio Mondiale e conservazione

Quando invii un contributo, il servizio riceve i dati necessari per esaminarlo. Possono comprendere il programma e il codice della referenza, le coordinate e la loro accuratezza, la data della rilevazione e il nominativo dell’operatore. Per inviare una correzione di coordinate, l’app richiede il nominativo e ti chiede di confermare l’invio dei due dati. I contributi sono conservati in Cloudflare D1. I contributi pubblicati possono restare nell’Archivio Mondiale finché sono utili per documentare le referenze radioamatoriali. Puoi chiederne la rettifica o la cancellazione contattando il titolare.

### Finalità e basi giuridiche

Trattiamo i dati strettamente necessari per eseguire le funzioni che richiedi, come firmare una cattura o ricevere ed esaminare il tuo contributo, ai sensi dell’articolo 6, paragrafo 1, lettera b) del GDPR. Se è prevista la pubblicazione facoltativa di dati personali, questa richiede un consenso specifico e revocabile ai sensi della lettera a) dello stesso articolo. I registri tecnici del servizio sono usati, nei limiti necessari, per diagnosticare errori e proteggere la sicurezza e l’integrità del servizio, sulla base del legittimo interesse del titolare ai sensi della lettera f).

### Cloudflare · log tecnici

Sul servizio sono attivi i log automatici delle richieste al Worker. Possono riportare data e ora, metodo e indirizzo della richiesta, codice di risposta ed errori. Il codice di verifica non scrive nei log il file fotografico né il corpo dell’upload. Cloudflare usa l’indirizzo IP per applicare un limite alle richieste di verifica degli originali. I log standard di Workers Logs hanno una conservazione massima di sette giorni. [Documentazione Cloudflare sui log](https://developers.cloudflare.com/workers/observability/logs/workers-logs/)

### Fornitori e trasferimenti

Cloudflare tratta per conto del titolare i dati necessari a ospitare il servizio e il database. Cloudflare e i suoi sub-responsabili possono trattare dati fuori dallo Spazio economico europeo. L’accordo Cloudflare prevede l’uso del quadro UE-USA per la protezione dei dati nei trasferimenti che vi rientrano e delle clausole contrattuali tipo della Commissione europea, con garanzie supplementari, per gli altri trasferimenti soggetti a restrizioni. Puoi chiedere al titolare informazioni o copia delle garanzie pertinenti. [Accordo Cloudflare sul trattamento dei dati](https://www.cloudflare.com/cloudflare-customer-dpa/)

### Google AdMob · pubblicità e scelte di privacy

A partire da Android 1.4, la versione gratuita usa Google AdMob. Per fornire, misurare e proteggere gli annunci, Google può trattare informazioni come l’indirizzo IP, identificatori del dispositivo, interazioni e dati diagnostici. L’indirizzo IP può essere usato per stimare la posizione approssimativa. La configurazione e le tue scelte determinano i trattamenti consentiti. Quando disponibile, puoi rivedere il tuo consenso nelle opzioni privacy degli annunci. Un abbonamento valido o un acquisto permanente rimuove gli annunci. Quando è richiesto il tuo consenso, puoi negarlo o revocarlo. Google descrive l’uso dei dati pubblicitari e le garanzie applicabili ai suoi trasferimenti internazionali. [Uso dei dati da parte di Google](https://policies.google.com/technologies/partner-sites) · [Garanzie per i trasferimenti](https://policies.google.com/privacy/frameworks)

### Acquisti

Google Play gestisce pagamenti, abbonamenti e ripristino. L’app verifica la firma delle ricevute sul dispositivo e vi conserva lo stato degli acquisti in forma cifrata per riconoscere i diritti anche offline. Lo sviluppatore non riceve i dati della carta. Il servizio delle licenze promozionali è separato dagli acquisti Play e tratta i dati necessari all’attivazione e al recupero della licenza. La richiesta include codice o riferimento della licenza, chiave pubblica, identificativo dell’app e della richiesta, data e firma.

### I tuoi diritti

Puoi chiedere accesso, rettifica, cancellazione e limitazione del trattamento. Ove applicabile, puoi chiedere la portabilità o opporti al trattamento. Puoi revocare il consenso senza pregiudicare il trattamento effettuato prima della revoca e presentare un reclamo all’autorità di controllo competente. In Italia puoi rivolgerti al Garante per la protezione dei dati personali.

## English

The data controller is Stefano Berno. For privacy requests, email [cbs.stefano.berno@gmail.com](mailto:cbs.stefano.berno@gmail.com).

### HAM Activator server · reference records and photo verification

HAM ACTIVATOR does not require a personal account. It uses location, when authorized, to find nearby references and attach the information you choose to your capture. Settings and drafts are managed on your device. When you export, print, share, or save a backup, the destination you choose receives the data needed for that action. Backups may include coordinates stored in metadata.

The HAM Activator server uses this data to maintain the World Archive of references and verify captures. The server does not use this data to profile users or for advertising tracking. The app’s photo archive is stored on your device. In versions that use legacy signing, the service receives the capture hashes and metadata and the photo stays on your device. Starting in Android 1.4, if you enable original photo upload, the Cloudflare signing service receives the original photo file, its hash, and the required metadata, including the capture identifier, UTC date and time, references, and any location and callsign included in the capture. The service hashes the received file, compares it with the hash supplied by the app, and returns a signature. The signing Worker processes the image to answer the request without keeping it on the server after verification. The app keeps the capture and its status on your device. While offline, the capture stays pending. The app can retry when connectivity returns as long as original upload remains enabled.

### SOS

In Android 1.4 the app keeps the SOS contacts you set up on your device. The prepared message can include location, time and callsign when available. If you open the SMS or WhatsApp composer, the messaging app receives the message text and recipient to prepare the message. Check these details before confirming the send. The photo-signing service is not involved in sending SOS messages. You can set your local emergency number. Messages can include available battery and location data. You confirm calls and sending in the selected app.

### World Archive and retention

When you submit a contribution, the service receives the data needed to review it. This may include the programme and reference code, coordinates and their accuracy, the observation date, and your operator callsign. To submit a coordinate correction, the app requires your callsign and asks you to confirm sending it with the coordinates. Contributions are stored in Cloudflare D1. Published contributions may remain in the World Archive while they are useful for documenting amateur radio references. You can contact the controller to request correction or deletion.

### Purposes and legal bases

We process data strictly necessary to perform a function you request, such as signing a capture or receiving and reviewing your contribution, under Article 6(1)(b) GDPR. Where optional publication of personal data is offered, it requires specific consent that you can withdraw under Article 6(1)(a). Technical service logs are used as necessary to diagnose errors and protect service security and integrity, based on the controller’s legitimate interest under Article 6(1)(f).

### Cloudflare · technical logs

Automatic request logs are enabled for the Worker. They can include the date and time, request method and URL, response code and errors. The verification code does not write the photo file or upload body to the logs. Cloudflare uses the IP address to rate-limit original photo verification requests. The maximum retention for standard Workers Logs is seven days. [Cloudflare documentation on Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/)

### Providers and transfers

Cloudflare processes data on behalf of the controller to host the service and its database. Cloudflare and its subprocessors may process data outside the European Economic Area. Cloudflare’s agreement provides for the EU–US Data Privacy Framework where it covers the transfer and the European Commission’s Standard Contractual Clauses with additional safeguards for other restricted transfers. You can ask the controller for information about or a copy of the relevant safeguards. [Cloudflare Data Processing Addendum](https://www.cloudflare.com/cloudflare-customer-dpa/)

### Google AdMob · advertising and privacy choices

Starting in Android 1.4, the free version uses Google AdMob. To deliver, measure, and protect ads, Google may process information such as IP addresses, device identifiers, interactions, and diagnostics. IP addresses can be used to estimate approximate location. The configuration and your choices determine the permitted processing. Where available, you can revisit your consent in the app’s ads privacy options. A valid subscription or permanent purchase removes ads. When your consent is required, you can refuse or withdraw it. Google describes its use of advertising data and its safeguards for international transfers. [How Google uses data](https://policies.google.com/technologies/partner-sites) · [Transfer safeguards](https://policies.google.com/privacy/frameworks)

### Purchases

Google Play handles payments, subscriptions and restoration. The app verifies receipt signatures on the device and stores encrypted purchase status there to recognise entitlements offline. The developer does not receive card details. The separate promotional licence service processes the information needed to activate and recover licences. The request includes the code or licence reference, public key, app and request identifiers, timestamp and signature.

### Your rights

You can request access, rectification, erasure and restriction of processing. Where applicable, you can request portability or object to processing. You can withdraw consent without affecting processing before withdrawal and lodge a complaint with the competent supervisory authority. In Italy, this is the Garante per la protezione dei dati personali.
