# Ore Tirocinio

Una pagina web per tenere il conto delle ore di tirocinio: segni le ore di ogni giorno, e lei calcola quante ne mancano e quando finirai.

**Link:** https://valestar500-cloud.github.io/Ore-Tirocinio/

## Cosa fa
- Calendario con le ore di ogni giorno (anche le mezze ore), presenza / smart working / assenza.
- Calcola la data di fine in base ai giorni in cui lavori, alle festività italiane e ai giorni di chiusura.
- Ti avvisa quando mancano ore da compilare o firme del tutor sul modulo.
- Ricorda ogni venerdì di mandare il resoconto settimanale.
- Riepilogo per settimana e tasto "Annulla" dopo le azioni più grosse.
- Con l'accesso Google i dati si sincronizzano tra telefono e computer. Ognuno vede solo i propri.

## Come si usa
1. Apri il link. Al primo avvio scegli il primo giorno, le ore al giorno e i giorni in cui lavori.
2. Indica la durata in **ore totali** oppure con la **data di fine** (basta una delle due, l'altra la calcola lei).
3. Tocca un giorno nel calendario e scegli le ore. Il pulsante "+ ½ ora" aggiunge la mezz'ora.
4. Spunta la firma del tutor quando la ricevi sul modulo. Il tasto **?** ricorda le regole del registro.

Le impostazioni (ingranaggio in alto) hanno una sezione "Opzioni avanzate" con giorni di chiusura, promemoria, backup e cancellazione dei dati.

## Pubblicarla su GitHub Pages
1. Carica nel repository `index.html`, `config.js`, `manifest.webmanifest` e le quattro immagini `.png` (l'icona).
2. Su GitHub: **Settings → Pages**, scegli il ramo `main` e la cartella `/ (root)`.
3. Dopo un minuto la pagina è online all'indirizzo di Pages.

Per cambiare la pagina basta sostituire `index.html`.

## Icona sulla Home del telefono
Apri la pagina dal telefono, tocca Condividi (iPhone, in Safari) o il menu ⋮ (Android, in Chrome) e scegli **Aggiungi alla schermata Home**. Si apre a schermo intero, come un'app. Se l'avevi già aggiunta, toglila e riaggiungila per vedere la nuova icona.

## Sincronizzazione (facoltativa)
Usa Firebase (piano gratuito Spark): accesso con Google e un documento per utente.
1. Crea un progetto Firebase, attiva **Authentication → Google** e **Firestore**.
2. Aggiungi il tuo dominio di Pages in **Authentication → Settings → Authorized domains**.
3. Copia `config.example.js` in `config.js` e incolla la configurazione web del progetto (è pubblica, non è un segreto).
4. Regole di Firestore: ognuno legge e scrive solo il proprio documento.
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
Senza `config.js` la pagina funziona lo stesso, ma i dati restano solo nel browser.

## Backup e privacy
- Dalle Opzioni avanzate puoi scaricare o copiare un backup dei tuoi dati e reimportarlo.
- **Non caricare mai su GitHub un file di backup**: contiene le tue ore.
