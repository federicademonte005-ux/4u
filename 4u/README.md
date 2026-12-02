# 4U – FORYOU

Demo di un'app per la salute pensata per tutte le età: bambini, ragazzi, adulti e over 60.
Progetto realizzato durante un hackathon.

## Come provarla

L'app è un unico file, `index.html`, senza installazioni né build.

- **In locale:** apri `index.html` con Chrome o Safari.
- **Online:** con GitHub Pages attivo (Settings → Pages → Branch `main`, cartella `/root`), l'app è su `https://federicademonte005-ux.github.io/4u/`.

Sul computer l'app compare dentro una cornice da smartphone; sul telefono va a schermo intero.

## Funzionalità

- Schermata iniziale 4U · FORYOU
- Scelta della fascia d'età (solo al primo accesso)
- Accesso con SPID (simulato, con consenso all'accesso al Fascicolo Sanitario Elettronico) oppure creazione di un account con email, password e conferma password
- Caricamento dei certificati in PDF
- Più profili per lo stesso nucleo familiare, con avatar donna o uomo
- "Come ti senti oggi?" con un assistente che guida la conversazione, classifica il problema e propone tre aiuti: consulto psicologico, contatto con un familiare (ragazzi, adulti o over) e medico di base. Si può scrivere o parlare con il microfono.
- **Profilo:** promemoria con calendario, storico visite, certificati
- **CUP:** collegamento al ReCUP della Regione Lazio
- **Prenotazione:** ricerca tra 61 prestazioni in ordine alfabetico, elenco delle strutture di Roma e prenotazione sul CUP ufficiale, con salvataggio della conferma nell'app
- **Prevenzione e profilassi:** screening e campagne vaccinali, filtrati per età
- **Medico di base:** contatti e messaggi
- **Vaccinazioni:** obbligatorie e raccomandate, secondo il calendario nazionale e la legge 119/2017
- **Segui la tua zona:** mappa di Roma con gli eventi sociali dei 15 Municipi e le indicazioni su Google Maps
- **Feedback:** valutazione con 5 faccine
- **Notifiche a colori:**
  - rossa: promemoria per il titolare;
  - gialla: promemoria per un familiare;
  - verde: eventi in "Segui la tua zona";
  - azzurra: valutazione di una prestazione.

## Accessibilità

- Palette viola e rossa ad alto contrasto, sopra la soglia di leggibilità WCAG AA.
- Nessuna informazione passa solo dal colore: ci sono sempre anche un'icona, un testo e un bordo.
- Font Atkinson Hyperlegible, progettato per chi vede poco.
- Pulsanti grandi almeno 44 px ed etichette per i lettori di schermo.
- Le animazioni si riducono se il sistema lo chiede.

## Modalità demo

- **"Carica la famiglia demo"** (prima schermata) crea Silvia, Marco, Giulia e Anna con visite, certificati e promemoria già pronti.
- Il **primo profilo** inserito è il titolare dell'app. I profili aggiunti dopo sono familiari, che ricevono i promemoria gialli.
- La prima volta che si entra in home arrivano in sequenza le 4 notifiche, una per colore.
- **Per ricominciare:** tieni premuto il logo **4U** in alto a destra per 2 secondi.

## Fonti dei dati

Strutture, programmi di screening e vaccinazioni provengono da fonti ufficiali:

- [Regione Lazio – ReCUP](https://regione.lazio.it/cittadini/salute/recup)
- [Regione Lazio – Screening oncologici](https://regione.lazio.it/enti/salute/screening-oncologici)
- [ISS EpiCentro – Calendario vaccinale](https://www.epicentro.iss.it/vaccini/calendario)
- [AIFA – Legge 119/2017](https://www.aifa.gov.it/it/web/guest/vaccini-obbligatori-e-a-offerta-gratuita-e-attiva-legge-119-2017)
- [Biblioteche di Roma](https://www.bibliotechediroma.it)
- [Roma Capitale](https://www.comune.roma.it)

Giorni e orari degli eventi sono dimostrativi.

Sono **simulati**:
- SPID;
- il medico di base (nome, email e messaggi);
- le chiamate ai familiari;
- la chat dell'assistente.
