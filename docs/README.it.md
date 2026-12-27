# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · **Italiano** · [Русский](README.ru.md)

**Sovracampionamento HIFI, elaborazione 4× e 28 modelli di amplificatori a valvole. Passa da A a B durante la riproduzione.**

Windows 10 / 11 x64 · [Programma di installazione](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_setup_Windows_1.2.3.exe) · [ZIP portatile](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_Windows_x64.zip) · [Versioni](https://github.com/20xin/20xin/releases/latest) · [Sito ufficiale](https://www.20xin.com/it/)

[Intel macOS 13.4+ · Prova per Mac senza autenticazione Apple](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip) · [HIFI](https://www.20xin.com/it/#hifi) · [SHA-256](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt)

L’app ha una firma ad hoc e non è stata autenticata da Apple. macOS può bloccare il primo avvio. Confronta lo SHA-256 con quello sul sito. Se viene bloccata, conserva il messaggio e fermati. Lascia attive le protezioni del sistema.

## 1.2.3 · Un passaggio familiare, due ascolti

### Sovracampionamento HIFI · SoXR

Seleziona HIFI nel routing e riproduci una traccia locale a 1,0×. Inizia senza filtri, armoniche o compensazione del guadagno. Confronta a pari volume. Se frequenza originale e di uscita coincidono, il lettore evita il ricampionamento. Windows offre uscita condivisa ed esclusiva. Il Mac usa Core Audio condiviso. Se il dispositivo lo permette puoi aumentare la frequenza fino a 384 kHz. Questo non recupera i dettagli assenti dalla registrazione.

Abbinamento automatico di frequenza e risoluzione fino a 384 kHz. A velocità normale con frequenze uguali evita la conversione. Upsampling ad alta precisione con SoXR. Sceglie una frequenza alta con preferenza per almeno 24 bit e attiva il campionamento dolce. Mantiene volume, silenziamento e dispositivo predefinito.

![Sovracampionamento HIFI](images/hifi-it.webp)

### Campionamento dolce   4×

Si calcolano tre punti tra due campioni. L’onda viene ricostruita a densità quadrupla, filtrata e inviata alla frequenza selezionata.

![Campionamento dolce](images/interpolate-it.webp)

### Simulazione valvole · Ampli classici

Scegli tra 79 voci per preamplificatore, pilota, potenza e rettificatrice. Puoi escludere ogni stadio o disattivare le valvole per ascoltare l’originale.

NHA-300B　·　JJ 6SN7 → JJ 6SL7 → Western Electric 300B

28 ampli con risposta individuale. Enfasi attiva per impostazione iniziale, regolabile in ascolto e salvata per uscita. Drive al 100% e protezione dai picchi reali invariati. L’enfasi accentua le differenze di timbro. I modelli approssimano gli apparecchi con misure, specifiche e stime.

![Ampli classici](images/ampmodels-it.webp)

[Simulazione valvole](images/tube-it.webp) · [Scegli il tuo timbro](images/hifi-it.webp)

### Confronto A/B

Anche in HIFI, A e B salvano ingressi, uscite, microfoni, volume e qualità. Copia duplica il gruppo attivo. Se cambia dispositivo o formato, la riproduzione riprende dallo stesso punto. Il silenziamento resta globale.

Imposta A e copia in B. A parità di volume cambia solo il filtro o l’ampli. Se cambi dispositivo o formato, dopo una breve pausa la musica riprende dallo stesso punto.

![A/B](images/ab123-it.webp)

### macOS · Intel · Prova per Mac senza autenticazione Apple

[Intel macOS 13.4+ · Prova per Mac senza autenticazione Apple](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip)

L’app ha una firma ad hoc e non è stata autenticata da Apple. macOS può bloccare il primo avvio. Confronta lo SHA-256 con quello sul sito. Se viene bloccata, conserva il messaggio e fermati. Lascia attive le protezioni del sistema.

Decomprimi lo ZIP e trascina l’intera app 20xinaudio.app in Applicazioni. Abbassa il volume, aggiungi un brano locale, scegli l’uscita e i canali sinistro e destro nel routing e avvia la riproduzione.

Il canto e i comandi vocali richiedono il permesso per il microfono. L’uscita Core Audio è condivisa. Per trasmettere, acquisisci l’audio dell’app o usa un dispositivo di loopback esistente. Il driver del cavo virtuale Windows non viene installato su Mac. Le impostazioni restano sul Mac. Scarica dal sito gli aggiornamenti per il tuo chip.

![macOS · Core Audio](images/mac123-it.webp)

### Voci · Segui la voce

Ogni microfono può seguire il solista o correggere l’intonazione sulla scala. Timbro ed effetti sono indipendenti. La guida vocale blocca l’intensità e ripristina il valore manuale allo spegnimento. Correzione naturale o scatti rapidi. Altro apre il mixer del microfono selezionato. Segui la voce o escludi gli effetti per microfono. Regola voce originale, riverbero ed eco.

### Windows · Trasmetti con il cavo 20xin

L’installazione e gli aggiornamenti Windows includono un driver audio firmato da Microsoft. Collega 20xin output nell’invio audio e scegli 20xin input come microfono nel software di streaming. Mantieni il dispositivo predefinito e non riportare il ritorno all’ingresso musicale. Ferma la riproduzione prima di cambiare dispositivo. Usa le cuffie, disattiva il doppio monitoraggio e controlla il feedback.

Se Windows chiede l’autorizzazione, verifica l’avviso del driver. È disponibile anche una versione portatile.

<details>
<summary><strong>1.2.3 · HIFI / Correzioni / Lettore e routing</strong></summary>

### HIFI

- **Confronto A/B**　Anche in HIFI, A e B salvano ingressi, uscite, microfoni, volume e qualità. Copia duplica il gruppo attivo. Se cambia dispositivo o formato, la riproduzione riprende dallo stesso punto. Il silenziamento resta globale.
- **Modalità HIFI**　HIFI esclude mix, separazione e microfoni. Abbassa prima l’amplificatore e confronta a 1,0× a pari volume.
- **HIFI · Frequenza e bit**　Abbinamento automatico di frequenza e risoluzione fino a 384 kHz. A velocità normale con frequenze uguali evita la conversione. Upsampling ad alta precisione con SoXR.
- **Ottimizza**　Sceglie una frequenza alta con preferenza per almeno 24 bit e attiva il campionamento dolce. Mantiene volume, silenziamento e dispositivo predefinito.
- **HIFI · Filtraggio 4×**　Tre punti intermedi per intervallo ricostruiscono l’onda a densità quadrupla. Dopo il filtraggio il suono esce alla frequenza scelta.
- **Formato uscita**　4× è la densità interna. A 48 kHz in uscita si ricostruisce a 192 kHz. I bit determinano la precisione. Il sovracampionamento non recupera dettagli persi.
- **Dispositivo e formato**　Condivisa segue il mixer di sistema. Esclusiva automatica privilegia la sorgente. In manuale puoi selezionare frequenza e bit supportati.

### Filtri e armoniche

- **HIFI · Regolazione live**　Regola filtri, H2 e H3 durante l’ascolto. In HIFI locale con una sorgente, il decoder elabora il segnale e rende fluidi i passaggi senza riaprire l’uscita.
- **Filtro digitale**　Otto filtri con fase lineare, minima o passa-alto a 18 Hz. La guida confronta le risposte e mostra il taglio.
- **Riferimento filtro**　Sorgente mantiene il taglio dopo il sovracampionamento. Uscita segue il dispositivo. Il passa-alto a 18 Hz rimane fisso. A filtro spento entrambe le opzioni sono inattive.
- **H2 / H3**　H2 e H3 aggiungono −35, −30 e −25 dBc. Più vicino a 0 è più forte. Il riferimento è un tono a piena scala. L’effetto dipende dal livello.
- **Modo armoniche**　28 ampli con risposta individuale. Enfasi attiva per impostazione iniziale, regolabile in ascolto e salvata per uscita. Drive al 100% e protezione dai picchi reali invariati.
- **Dither automatico**　Riducendo a interi a 16 o 24 bit, un leggero rumore triangolare disperde la distorsione di quantizzazione. Silenzio, campioni esatti e aumento di risoluzione restano senza rumore aggiunto.
- **Margine di livello**　Abbassa entrambi i canali per lasciare spazio ai picchi di filtri e armoniche. Prova −1 dB.

### Correzioni

- **Silenzia**　Corretto il silenziamento persistente dopo una disconnessione. Solo un clic attiva il muto generale. F12 e la protezione dal feedback fermano la riproduzione senza cambiarlo.
- **Uscita monitor**　Con una sola uscita locale si tenta una ripresa nello stesso punto e sullo stesso dispositivo. Se cambia o il tentativo fallisce, la riproduzione si ferma.
- **Ripeti brano**　Corretta la ripetizione con il pannello qualità aperto. HIFI a velocità normale con una sola uscita mantiene il flusso. Lo stato si aggiorna subito all’arresto.
- **Buffer audio**　Corretta l’attesa a 384 kHz con buffer grandi. Il ritorno all’uscita condivisa rimuove i formati forzati incompatibili. In caso di rifiuto si prova il precedente.
- **Filtri e armoniche**　Margine di picco in base alle armoniche. Applica frequenza e bit insieme e riprendi senza arresti ripetuti.
- **Preset**　I nomi dei vecchi formati non vengono più letti come numeri. A/B e regolazioni restano disponibili. Migliorata la distinzione vocale tra mix e traccia.
- **Feedback**　Gli errori indicano fase e codice. La bozza resta sul dispositivo. Se riprovi senza modifiche, lo stesso ID evita duplicati.

### Stereo e tracce IA

- **Stereo**　Profili per dispositivo, abbinamento esclusivo, protezione dei picchi e armoniche opzionali. Dinamica migliorata in stereo, separazione IA e velocità normale.
- **Separazione IA**　Mix in virgola mobile a 48 kHz, protezione dei picchi e ordine fisso. La trascrizione separa voci e strumenti, riunisce il vibrato e conserva le pause.
- **Mixer**　Voce solista, armonie e strumenti analizzati separatamente. Pause degli assoli conservate. Un pentagramma per chitarra, doppio opzionale per tastiera e durata autonoma delle note negli accordi.
- **Strumento solista**　I frammenti di vibrato vengono riuniti. Prima lo spartito completo, poi la rifinitura per parte. Meno note spurie nei passaggi veloci, pause rispettate in automatico e con lo strumento solista.
- **Anticlip**　La protezione del picco reale stima i picchi tra campioni e riduce entrambi i canali prima del sovraccarico. Vale anche per l’esportazione.

### Voci

- **Intonazione**　Ogni microfono può seguire il solista o correggere l’intonazione sulla scala. Timbro ed effetti sono indipendenti.
- **Segui la voce**　La guida vocale blocca l’intensità e ripristina il valore manuale allo spegnimento. Correzione naturale o scatti rapidi. Altro apre il mixer del microfono selezionato.
- **Escludi effetti**　Segui la voce o escludi gli effetti per microfono. Regola voce originale, riverbero ed eco.
- **Uscita streaming**　Installazione e aggiornamenti includono un driver firmato da Microsoft. 20xin output e 20xin input appaiono quando attivi il cavo.
- **20xin input**　Applica e avvia la riproduzione. Scegli 20xin input come microfono di streaming ed evita il doppio ascolto.
- **Verifica feedback**　L’invio in diretta associa i ritorni di registrazione e blocca collegamenti errati. Controllo del feedback, routing e colori semplificati.

### Lettore e routing

- **Aggiungi cartella**　Aggiungere o trascinare una cartella include tutte le sottocartelle. I percorsi distinguono i nomi uguali. F5 aggiunge nuovi brani mantenendo l’ordine.
- **Routing**　Ingresso musica e uscita monitor possono seguire il sistema. Percorsi multipli, verifica di duplicati e circuiti di ritorno, guida iniziale.
- **Qualità audio**　Il dither automatico è inizialmente spento. Applica frequenza e bit insieme per riprendere dopo una breve pausa. Grafici dal monitor e dall’uscita di ascolto.
- **Lista delle canzoni**　Ricerca, salto per iniziale, forma d’onda, menu della velocità e tema del Capodanno lunare. L’aggiornamento riprende e verifica i file grandi per blocchi.
- **Comandi vocali**　Modello vocale integrato, migliore trascrizione degli assoli e ordine fisso delle tracce. Grafico dell’intonazione in diretta. Correzioni per vecchi preset e comandi vocali sui canali.
- **UI**　Scuro classico · Inchiostro lunare · Capodanno lunare · Albicocca · Luce polare · Ossidiana e oro
- **www.20xin.com**　Diagnostica e statistiche riviste. I termini di mixaggio vengono inviati solo se scegli di condividerli. Sito ufficiale www.20xin.com.

</details>

## Trascrizione per parte

Voce principale, armonie e strumenti sono analizzati separatamente. Le note del vibrato vengono riunite, le pause dell’assolo restano e il pentagramma si adatta allo strumento. Confronta i passaggi veloci o sovrapposti con l’originale.

**EQ dinamico a 24 bande · 5 ritardi indipendenti · 29 canali di mixaggio · 80 preset di effetti**

### Ripeti le battute che vuoi studiare

Premi A all’inizio del passaggio e B alla fine. Il lettore ripete subito il tratto selezionato, evidenziato sulla forma d’onda e sullo spartito.

Trascina sullo spartito o scegli «Scegli tratto» e fai clic sul primo e sull’ultimo battito. Entrambi sono inclusi.

Il lettore e lo spartito condividono A e B. Cambia notazione, velocità o direzione senza perdere la selezione. Disattivando il ciclo mantieni i punti. Scegli «Cancella» o cambia brano per rimuoverli.

La musica parte subito. Il computer riconosce il ritmo, gli accordi e la melodia in background. A sinistra scegli tra numeri e pentagramma, a destra sfogli la playlist.

**60%–200%** · Fai clic sullo spartito per aprirlo. Usa la rotella o +/− per lo zoom, fai clic su un battito per spostarti e premi Esc per tornare.

Con Ctrl+F cerca titoli, file o iniziali pinyin. Trascina la barra dell’elenco. In basso scegli da 0,3× a 3,0× e naviga sulla forma d’onda.

- Modello vocale facoltativo nello spartito intero. Altezza e correzione visibili durante il canto. Ordine fisso delle tracce, ricerca e navigazione sulla forma d’onda.
- Ogni movimento ha una casella. Un accordo che dura quattro movimenti appare quattro volte. Il rosso indica il movimento attuale, la linea ne mostra l’avanzamento e il verde segnala il prossimo cambio. Il conto alla rovescia in secondi segue velocità e direzione di riproduzione.
- Il lettore stima localmente BPM, metro, tonalità e accordi. Fai clic sul metro prima della tonalità per raggruppare i movimenti o impostare l’inizio della battuta. La correzione vale per il brano durante questa sessione. Il tempo libero e gli arrangiamenti complessi possono influire sulla precisione. Le pause e i movimenti incerti restano vuoti.
- **Aggiornamenti.** A ogni avvio l’app cerca aggiornamenti e ti avvisa se è disponibile una nuova versione. Decidi tu quando installarla. Al primo avvio dopo l’aggiornamento, le novità appaiono nella lingua scelta tra le 11 disponibili. Puoi rileggerle in **Aggiorna → Novità**. Le note di aggiornamento si adattano al testo con meno spazio tra i paragrafi.

![Melodia in notazione numerica, accordi e forma d’onda nel lettore](images/player-it.png)

![Apri spartito](images/score-it.png)

Nello spartito intero scegli Registrazione solista per uno strumento o melodia e parti per gli ensemble. Il modello vocale avanzato è incluso. I brani restano sul computer. Melodie in ensemble densi, pause e glissati rapidi possono contenere errori. Confronta lo spartito con la registrazione durante lo studio.

## Regolazione di cuffie e diffusori

| Cosa si sente | Come intervenire |
| --- | --- |
| **Bassi poco corposi** | Usa un filtro low shelf per dare peso ai bassi e l’EQ parametrico per bilanciare cassa e basso. |
| **Bassi gonfi o con code lunghe** | Attenua la banda di risonanza e controlla i picchi con l’EQ dinamico o il compressore della banda bassa. |
| **Voci ovattate** | Riduci l’accumulo nei medio-bassi e regola la presenza. Dopo la separazione puoi intervenire sulla sola voce principale. |
| **Sibilanti o piatti aggressivi** | Usa il de-esser sulla voce e l’EQ dinamico sugli acuti. Imposta soglia e attenua&shy;zione massima per conservare i dettagli a basso livello. |
| **Centro poco definito in cuffia** | Regola il crossfeed, l’ampiezza stereo e le dimensioni dell’immagine sonora. |
| **Immagine spostata sui diffusori** | Regola i ritardi sinistro e destro dal punto di ascolto. Allinea separatamente bassi, medi e alti e centra le basse frequenze. |

Salva una scena per ogni dispositivo. Copia A in B e confronta lo stesso passaggio a volume percepito simile. Il trattamento agisce sul segnale riprodotto. Il risultato dipende dai trasduttori, dalla vestibilità delle cuffie, dalla posizione dei diffusori e dall’acustica.

## Mixaggio professionale e mastering

**29 catene di elaborazione indipendenti** per 24 canali musicali, 2 microfoni, bus di accompagnamento, bus vocale e master. Il programma stima fino a 24 tracce da un file stereo. Ascolta ogni traccia in solo, verifica eventuali residui delle altre parti, assegna i ruoli e blocca i canali da escludere dal mix automatico.

Controlla altezza, scarto e correzione mentre canti. Le tracce mantengono l’ordine. Regola strumento, canale o immagine globale. Il file di revisione ripristina solo i valori applicati.

HTDemucs separa voce, batteria, basso, chitarra, pianoforte e altri suoni. YAMNet e le proprietà acustiche affinano la separazione. Sono disponibili fino a 24 canali. I suoni incerti restano in Altro.

![Mixer](images/mixer-it.png) · [Separazione IA](images/route-it.png)

| Modulo | Funzioni e intervalli |
| --- | --- |
| **Mixer** | 321 imposta&shy;zioni × 29 catene + 16 controlli globali = **9.325 valori per scena**. Fader da −48 a +12 dB, guadagno in ingresso ±18 dB. |
| **EQ dinamico** | **24 bande per catena**. 24 Hz–20 kHz, Q 0,2–14, guadagno ±15 dB con passi di 0,1 dB, intervallo dinamico ±12 dB. |
| **Routing EQ** | Stereo, Mid, Side, sinistra o destra. 8 sorgenti di rileva&shy;mento. Attacco 0,2–160 ms, rilascio 10–1.800 ms. |
| **Compres&shy;sore** | Rapporto 1:1–20:1, attacco 0,1–250 ms, rilascio 8–2.400 ms. Sidechain, compres&shy;sione parallela, gate e controllo dei transienti. |
| **Multi&shy;banda** | 3 compressori indi&shy;pendenti. Frequenze di incrocio 45–650 Hz e 900 Hz–14,5 kHz. Fino a 12:1 per banda. |
| **De-esser** | 2,5–14 kHz, attenua&shy;zione massima 18 dB. Ascolto in solo della banda di rileva&shy;mento. |
| **Immagine stereo** | Ampiezza 0–200%, crossfeed 0–80%, bassi in mono 0–450 Hz, rotazione ±45°. |
| **Ritardi** | 5 ritardi indi&shy;pendenti per bassi, medi, alti, sinistra e destra. **0–40 ms con passi di 0,05 ms** ciascuno. |
| **Riverbero ed eco** | Pre-ritardo 0–160 ms, imposta&shy;zione RT60 0,15–9 s, eco 10–1.500 ms. |
| **Due microfoni** | 16 timbri vocali. Correzione indi&shy;pendente 0–100%, traspo&shy;sizione ±5 semitoni, regolazione fine ±50 cent. La voce attiva l’attenua&shy;zione selettiva dell’accom&shy;pagna&shy;mento. |
| **Limiter** | Soglia massima da −18 a 0 dB, rilascio 10–1.000 ms. |
| **Mix auto** | 26 stili e 80 preset di effetti. Il cambio di stile sostituisce il mix automatico precedente e mantiene le regolazioni manuali. |
| **Ingressi e uscite** | Usa i dispositivi predefiniti o fino a quattro coppie in ingresso e quattro in uscita. Per lo streaming aggiungi l’uscita del cavo virtuale e scegli la registrazione come microfono. Vengono controllati duplicati e loop. WASAPI · 32–384 kHz |
| **Export** | WAV PCM a 24 bit, WAV float a 32 bit, FLAC a 24 bit, ALAC, MP3 320 kbps, AAC 256 kbps o Opus 192 kbps. Il file originale resta intatto. |

[Mixer](images/mixer-it.png) · [EQ dinamico](images/dynamic-eq.png) · [Piano di regolazione](images/plan.png) · [Microfoni](images/vocals-it.png)

## Comandi vocali e di testo offline

Scegli il microfono per i comandi o scrivi la richiesta. Il piano mostra la destinazione, il valore precedente, quello nuovo e il motivo della modifica. Puoi annullare le modifiche e confrontare A/B.

`più bassi` · `allarga la scena sonora` · `avvicina la voce`

11 lingue per l’interfaccia e 10 per il riconoscimento vocale. Entrambe le grafie cinesi usano il mandarino. I modelli inclusi funzionano sul computer. [Esempi di comandi](VOICE.md)

<details>
<summary><strong>Installazione e privacy</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 e Microsoft Visual C++ x64. Il programma di installazione segue la lingua di Windows e usa l’inglese se non è supportata.

Su Windows 1.1.18 aggiorna dall’app o estrai lo ZIP di aggiornamento fuori dalla cartella di installazione. Chiudi l’app, esegui updata/update.exe e scegli il file 20xinaudio.exe installato. Per versioni precedenti usa il programma di installazione completo.

20xinaudio_setup_Windows_1.2.3.exe · [ZIP di aggiornamento · 1.1.18 → 1.2.3](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_update.zip) · [Sorgenti e compilazione](https://github.com/20xin/20xin/releases/download/v1.2.3/FFmpeg-source-and-build.zip)

Il programma di installazione non ha firma Windows Authenticode. Confronta il valore SHA-256 con [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt). Il controllo degli aggiornamenti e il caricamento dei banner usano Internet. Statistiche e segnalazioni di errori sono facoltative.

L’invio di uso ed errori è facoltativo. Disattiva il conteggio annunci in Diagnostica. Per gli IP serve un consenso distinto. Le frasi approvate restano 90 giorni senza audio.

</details>

[Runtime](https://learn.microsoft.com/it-it/cpp/windows/latest-supported-vc-redist) · [Privacy](PRIVACY.md) · [Licenze](LICENSES.md) · [Segnala un problema](https://github.com/20xin/20xin/issues) · [Sostieni](https://www.20xin.com/it/support/)
