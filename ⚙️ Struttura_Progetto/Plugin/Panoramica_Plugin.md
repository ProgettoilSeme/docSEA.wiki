# 🔌 Panoramica Plugin

Il Plugin WordPress SEA, sviluppato da [Cooperativa Sociale ProgettoilSeme](https://www.progettoilseme.it/), è composto principalmente dall'API raccolta nella cartella gLib per rispondere alle esigenze interne di supporto ai servizi e all'amministrazione del progetto social-economy.
### - sea-plugin
  - doc-md: contiene parte della documentazione interna generata con pandoc
  - ==gLib==: libreria interna
    - ==Api==: gestione impostazione del plugin
      - ==Callbacks==: classi che raccolgono tutte le callback 
    - ==Base==: classi di gestione basilari
      - ==Int==: interfaccia che definisce l'accesso interno dei servizi esposti verso il tema
    - ==Include==: file con funzioni che forniscono un accesso ai servizi della libreria al tema
    - ==Pages==: contiene la classe di registrazione principale del plugin
  - languages: contiene i file per la traduzione in standard WP 
  - src
    - scripts: contiene i JS richiamati dalle pagine di servizio amministrativo
    - styles: contiene gli stili legati ai servizi delle pagine di amministrazione
  - templates: contiene i sorgenti per la formattazione delle pagine di amministrazione
## gLib

gLib è una Libreria di classi PHP compatibili con la versione 8.3 o superiore che fornisce una serie di servizi completi di amministrazione interna, modulata da pagine apposite in formula "*standard*". 
 
Per avere maggiori dettagli consulta la documentazione tecnica interna generata con phpDocumentor .
## Autore

**G. Codazzi**  
[Link ProgettoilSeme](https://www.progettoilseme.it)
## Versione

Versione: `1.0.0`  
Data primo di rilascio: `2025-04-30`
Progetto: [social-economy](https://github.com/ProgettoilSeme/social-economy)

## toDo - aggiornato al 22 maggio 2025

- [ ] ridirezione login: da rivedere, perché il comportamento non è quello atteso
- [ ] da implementare anche per il prodotto la possibilità di aggiungere infinite sedi/indirizzi
- [ ] 
### Servizi principali del plugin

- Dashboard per l'attivazione dei servizi SEA
- Pannello di statistiche per il monitoraggio interno del buon comportamento dei servizi
- Amministrazione delle Categorie
- Amministrazione (dedicata) degli utenti SEA
- <span style="color: white; background-color: red; padding: 0 2px; border-radius: 2px;">
⚠️ Critico ! Può rendere instabile il codice
</span> Amministrazione dei profili SEA 
- Amministrazione dei Fornitori
- Amministrazione dei Prodotti
- (toDo) Configurazione SMTP per invio email
### Come estendere i servizi
1. Copia la classe [AdminMyClass](classes/gLib-Base-AdminMyClass.html) e segui le istruzioni nei commenti
2. Aggiungi il metodi di callback nella sezione di libreria dedicata copiando il file [MyClassCallbacks](classes/gLib-Api-Callbacks-MyClassCallbacks.html).
3. Aggiungi l'ID di attivazione del servizio nella classe [BaseController](classes/gLib-Base-BaseController.html).
4. Dichiara la classe nella Init e "*attivare*" il servizio dal pannello di amministrazione del plugin.

Per maggiori dettagli, consulta la documentazione delle singole classi e metodi.
### Logica Generale

Il plugin gestisce sia il backend che il frontend per l'amministrazione di servizi dedicati al terzo settore.

Si tratta di gestire i dati di un marketplace ma senza scopo di lucro, dove i profili delle utenze proprietarie testite sono suddivise in 4 ruoli, ognuno con due permessi valorizzati in modo diverso:
- fornitore senza scopo di lucro:
	- manage_own_assets: true
	- view_profit: true
- fornitore:
	- manage_own_assets: true
	- view_profit: false
- utente senza scopo di lucro:
	- manage_own_assets: false
	- view_profit: true
- utente:
	- manage_own_assets: false
	- view_profit: false

Oltre a questi profili è aggiunto un profilo amministrativo "*SEA_admin*" interno che fornisce un accesso parziale al pannello di amministrazione WordPress limitatamente ai servizi meno pericolosi del plugin, per evitare "*danni*" provenienti da cattiva gestione da parte di personale non tecnico a cui viene assegnata l'amministrazione dei dati e degli utenti gestiti dal plugin.

Il sito non è pensato per gestire transazioni economiche, dato che il valore scambiato è l'accordo tra le parti aventi differenti interessi. Ad esempio un utente del terzo settore potrebbe avere necessità di suppellettili che un altro utente può mettere a disposizione.

La complessità amministrativa è quindi discreta: oltre a gestire i nuovi profili, vanno gestiti i dati dei fornitori e dei loro prodotti.

Il plugin fornisce anche un supporto diretto e indiretto al frontend, secondo una logica standardizzata:
- nel momento in cui accedo a una pagina per inizializzarla, chiamo una funzione PHP che prende i dati da DB
- se la request proviene da backend, viene gestita dalle Session API di WordPress tramite POST
- se la request proviene da frontend ed è una modifica, viene gestita da chiamate AJAX sempre tramite POST
- se la request proviene da frontend è per un recordset visualizzato a blocchi, viene gestita con le REST API

