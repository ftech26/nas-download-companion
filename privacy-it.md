---
layout: default
title: Informativa sulla privacy — NAS Download Companion
---

# Informativa sulla privacy — NAS Download Companion

Ultimo aggiornamento: 17 dicembre 2026.

**Titolare del trattamento / sviluppatore:** Fonzotech — contatto: fonzotech@proton.me.

NAS Download Companion è un'estensione per browser indipendente che permette di gestire il Download Center del proprio NAS UGREEN (UGOS Pro). **Non è affiliata, approvata né sponsorizzata da UGREEN.**

## In breve

- L'estensione **non raccoglie dati personali** e **non ha server propri**: non esiste alcun backend dello sviluppatore.
- **Nessuna telemetria, analisi d'uso, pubblicità o tracciamento.**
- Le richieste di rete vanno **solo al NAS configurato dall'utente** (e, se si sceglie la modalità UGREENlink, anche all'indirizzo `ug.link` per ricavare l'indirizzo del NAS).
- Nulla viene venduto, condiviso o trasferito a terzi dallo sviluppatore.

## Dati trattati e dove restano

| Dato | Scopo | Dove è conservato |
|---|---|---|
| Nome, indirizzo e modalità di connessione del NAS | Collegarsi al NAS | Archiviazione locale dell'estensione, sul tuo dispositivo |
| Access Token OpenCLI oppure utente/password del NAS | Autenticarsi sul NAS | Per impostazione predefinita solo in memoria di sessione del browser (si perde alla chiusura). Se attivi la cassaforte, resta cifrato (AES-GCM, chiave derivata dalla tua passphrase) nell'archiviazione locale. Non vengono mai scritti in chiaro su disco né inviati a terzi |
| Impostazioni (cartella di destinazione, tema, lingua, opzioni) | Funzionamento dell'estensione | Archiviazione locale dell'estensione |
| Elenco dei download e cronologia degli stati (fino a 200 voci, con retention configurabile) | Mostrare lo storico | Archiviazione locale dell'estensione; i dati dei download sono letti dal tuo NAS |
| Categorie definite dall'utente | Organizzare i download | Archiviazione locale del browser |
| Link selezionati o raccolti dalle pagine | Inviarli al tuo NAS | Elaborati sul dispositivo e inviati solo al tuo NAS quando lo richiedi. La raccolta automatica dei link magnet è disattivata finché non la attivi e solo sui siti che autorizzi |

Questi dati risiedono sul tuo dispositivo e nel tuo NAS. Lo sviluppatore non vi ha accesso.

## Permessi del browser

L'estensione richiede solo i permessi necessari alle sue funzioni (archiviazione, timer per l'aggiornamento periodico, menu contestuale, accesso alla scheda attiva su tua azione, iniezione di uno script per raccogliere i link). I permessi **opzionali** (notifiche, intercettazione dei download, accesso ai siti) vengono richiesti solo quando attivi la funzione corrispondente e puoi revocarli in qualsiasi momento dalle impostazioni del browser.

## Servizi di terze parti

- **Il tuo NAS UGREEN**: le credenziali e i comandi vengono inviati al NAS che hai configurato, tramite HTTPS. Il trattamento dei dati sul NAS è regolato dalle condizioni di UGREEN e dalla tua configurazione.
- **UGREENlink (`ug.link`)**: solo se scegli questa modalità, l'estensione contatta `ug.link` per ricavare l'indirizzo del NAS. Non vengono inviate credenziali.

## Conservazione e cancellazione

I dati restano finché non li elimini. Rimuovendo un NAS dall'estensione vengono cancellati la sua configurazione, la cronologia e i segreti associati. Disinstallando l'estensione vengono eliminati tutti i dati locali.

## Sicurezza

Comunicazione solo via HTTPS, nessun codice remoto, nessun `eval`, politica di sicurezza dei contenuti restrittiva, segreti redatti dai messaggi di errore e dai log, comandi accettati solo dalle pagine dell'estensione.

## Minori

L'estensione non è rivolta ai minori e non raccoglie alcun dato.

## I tuoi diritti

Poiché lo sviluppatore non raccoglie né conserva dati personali, non ha dati da esportare o cancellare. Puoi eliminare i dati locali in qualsiasi momento rimuovendo il NAS o disinstallando l'estensione. Per domande scrivi a fonzotech@proton.me; per reclami puoi rivolgerti al Garante per la protezione dei dati personali.

## Modifiche

Eventuali modifiche saranno pubblicate in questa pagina con una nuova data di aggiornamento.
