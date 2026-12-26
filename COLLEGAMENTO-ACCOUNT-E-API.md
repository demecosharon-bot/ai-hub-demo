# AI HUB — Collegamento degli account e modalità di accesso

## Decisione di prodotto

AI HUB deve restare indipendente dai singoli fornitori e, nel tempo, offrire più modalità di utilizzo. La disponibilità di una modalità dipende però dalle interfacce ufficiali e dalle condizioni di ciascun provider: non si deve promettere che un abbonamento consumer consenta automaticamente l'uso del servizio da un'app esterna.

## Modalità previste

### 1. Confronto manuale gratuito — disponibile nella demo
- L'utente copia lo stesso prompt e lo invia personalmente a ChatGPT, Claude e Gemini.
- Incolla le risposte in AI HUB.
- Nessuna chiave API e nessuna chiamata API da AI HUB.
- Restano applicabili le condizioni e le impostazioni privacy dei servizi esterni.

### 2. Account personali — possibilità futura, solo tramite integrazioni ufficiali
- Valutare provider per provider se esiste un flusso ufficiale di autorizzazione OAuth o un'altra integrazione esplicitamente consentita per applicazioni di terze parti.
- Il semplice login Google, Apple o email non equivale all'autorizzazione a inviare prompt ai modelli.
- Un abbonamento ChatGPT Plus, Claude Pro o Gemini Advanced non deve essere considerato un credito API né una garanzia di accesso programmatico.
- Non chiedere mai all'utente password, codici 2FA, cookie o token di sessione dei siti consumer.
- Non automatizzare scraping, reverse engineering o riutilizzo non autorizzato delle sessioni web.
- Se un provider non offre un'integrazione ufficiale compatibile, mostrare chiaramente che il collegamento non è supportato e mantenere disponibile la modalità manuale.

### 3. API — modalità automatica futura
- Supportare chiavi API personali e, se sostenibile, credenziali gestite da AI HUB.
- Le chiavi devono essere gestite lato server, mai inserite nel codice frontend, nel repository, nei log o nei messaggi di errore.
- Prima di ogni richiesta mostrare provider/modello selezionato e informazione sui costi disponibili.
- Distinguere costo stimato e costo effettivo; se i dati di utilizzo o i prezzi non sono disponibili, indicarlo senza inventare importi.
- Prevedere limiti di spesa, rate limiting, timeout, retry controllati e gestione indipendente degli errori dei provider.
- Le credenziali gestite da AI HUB richiedono un backend sicuro, autenticazione, gestione segreti e un modello commerciale trasparente; non fanno parte della demo gratuita.

## Architettura raccomandata

Adottare un livello di integrazione a adapter, uno per provider, separando:
1. interfaccia utente e scelta della modalità;
2. autorizzazione/gestione credenziali;
3. adapter specifico del provider;
4. normalizzazione delle risposte e dei metadati di utilizzo;
5. calcolo e presentazione dei costi.

Ogni adapter deve dichiarare esplicitamente quali funzioni supporta: login/autorizzazione ufficiale, API, modelli disponibili, metadati di costo e limiti. L'assenza di una funzione non deve essere mascherata da una simulazione.

## Requisiti di sicurezza e trasparenza

- Mai raccogliere password dei servizi consumer o codici di autenticazione.
- Mai salvare chiavi in localStorage, sessionStorage o file statici.
- Non inviare dati a un provider senza un'azione esplicita dell'utente.
- Informare l'utente che il prompt viene trasmesso al provider selezionato.
- Ridurre al minimo log e conservazione dei prompt e delle risposte.
- Distinguere sempre chiaramente modalità manuale, API e qualsiasi eventuale collegamento account ufficiale.
- Non presentare una funzione come disponibile finché non è stata verificata con documentazione ufficiale e test reale.

## Stato nella versione di dicembre 2026

| Funzione | Stato |
|---|---|
| Confronto manuale ChatGPT / Claude / Gemini | Disponibile nella demo |
| Collegamento OAuth agli account consumer | Non implementato; da verificare provider per provider |
| Chiamate API automatiche | Non implementate |
| Gestione sicura delle chiavi API lato server | Richiede backend; non presente nella demo statica |
| Gestione centralizzata delle credenziali AI HUB | Fuori dallo scope della demo gratuita |

## Criterio di accettazione

L'utente deve capire prima di iniziare quale modalità sta usando, quali account o credenziali sono necessari, se ci sono costi e quali dati vengono trasmessi. In caso di integrazione non supportata, AI HUB deve dichiararlo e offrire il confronto manuale come alternativa.
