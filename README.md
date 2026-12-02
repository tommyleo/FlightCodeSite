# FlightCodeSite

Landing statica per FlightCode e FlightCodePI. La cartella `public` contiene tutti i file da pubblicare. HTML e CSS sono pronti da servire direttamente.

## Anteprima

Apri `public/index.html` per vedere la pagina. Il pulsante del configuratore usa il percorso IIS `/configurator/`, disponibile quando la directory virtuale è configurata.

## Pubblicazione su IIS

1. Copia il contenuto di `public` in una cartella dedicata sul server, ad esempio `C:\inetpub\FlightCodeSite`.
2. Nel sito IIS di FlightCode, aggiungi la directory virtuale `configurator` e falla puntare alla cartella di pubblicazione attuale del configuratore.
3. Controlla in HTTPS che `/configurator/` carichi la pagina, gli asset e i file firmware. Prova anche la connessione USB dal browser.
4. Imposta la nuova cartella come percorso fisico della root del sito IIS e assicurati che `index.html` sia un documento predefinito.
5. Ricontrolla la home e il collegamento al configuratore sul dominio pubblico.

Per aggiungere una pagina, crea una cartella in `public` con il suo `index.html` e aggiungi il collegamento nella navigazione.
