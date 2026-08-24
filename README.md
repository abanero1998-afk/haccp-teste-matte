# HACCP Teste Matte Pro

Sistema professionale di gestione HACCP per ristorazione / cucina.

## Funzionalità

- **Fornitori**: anagrafica completa con categorie, contatti e note
- **Timer multipli**: timer indipendenti con allarme sonoro e vibrazione
- **Pulizia**: checklist con frequenza e scadenze
- **Controllo Scadenze**: prodotti con alert automatici (scaduto / in scadenza)
- **Frigoriferi**: anagrafica + log temperature con allarme fuori range
- **Controllo Olio**: TPM, qualità, azioni (filtro/sostituzione)
- **Tracciabilità**: lotti con fornitore, date, ubicazione
- **Etichetta Rapida**: genera e stampa etichette (compatibile stampanti termiche via browser print)
- **Abbattimento**: registrazione cicli con temp in/out, durata, esito
- **Report & Export**: JSON completo + report testuale per ispezioni
- **Suoni + Notifiche**: beep, allarmi, notifiche browser
- **PWA ready**: installabile su tablet/telefono

## Come usare

1. Apri `index.html` in un browser moderno (Chrome/Edge consigliato)
2. Oppure servi la cartella con un web server locale:
   ```bash
   npx serve .
   # oppure
   python -m http.server 8080
   ```
3. Per uso quotidiano su tablet: "Aggiungi a schermata Home"

## Stampante etichette

L'app usa `window.print()` con CSS ottimizzato per etichette termiche (~60mm).  
Collega la stampante termica al dispositivo e selezionala nella finestra di stampa.  
Per integrazione avanzata (QZ Tray / ESC-POS) è possibile estendere la funzione `generaEtichetta()`.

## Dati

Tutti i dati sono salvati in **localStorage** del browser (nessun server necessario).  
Usa "Esporta" regolarmente per backup.

## Sviluppato per Teste Matte
HACCP Pro v1.0
