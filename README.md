# Dominare o Essere Dominati 👑🤷

Un sito web interattivo per GitHub Pages che permette agli utenti di scegliere ogni giorno se vogliono "dominare" o "essere dominati". La scelta si resetta automaticamente ogni giorno alle 7:00.

## 🚀 Funzionalità

### Per gli utenti
- **Schermata principale** con inserimento nome e scelta tra due pulsanti
- **Scelta persistente** durante la giornata (salvata in localStorage)
- **Reset automatico** ogni giorno alle 7:00
- **Pulsante "Cambia idea"** per modificare la scelta durante il giorno
- **Tema chiaro/scuro** con persistenza

### Per l'admin
- **Pannello admin** protetto da password
- **Statistiche in tempo reale**: totale, dominare, essere dominati
- **Lista risposte** con nome, scelta e orario
- **Aggiornamento automatico** dei dati

## 📦 Deploy su GitHub Pages

### Metodo 1: Tramite interfaccia GitHub (più semplice)

1. Crea un nuovo repository su GitHub (es. `dominare-sito`)
2. Carica il file `index.html` nel repository
3. Vai in **Settings** → **Pages**
4. In **Source** seleziona "Deploy from a branch"
5. Seleziona branch `main` e folder `/ (root)`
6. Clicca **Save**
7. Il sito sarà disponibile su https://pisans-it.github.io/dominante_o_dominata/

### Metodo 2: Tramite linea di comando

```bash
# Inizializza git
git init
git add .
git commit -m "Initial commit: sito dominare o essere dominati"

# Crea repository su GitHub e collega
git remote add origin https://github.com/TUOUSERNAME/dominare-sito.git
git branch -M main
git push -u origin main

# Poi abilita GitHub Pages dalle impostazioni del repository
```

## ⚙️ Configurazione

### Cambiare la password admin
Nel file `index.html`, cerca questa riga (circa linea 520):
```javascript
const ADMIN_PASSWORD = 'admin123'; // Cambia questa password!
```
Sostituisci `'admin123'` con la tua password sicura.

### Cambiare l'orario di reset
Cerca questa riga:
```javascript
const RESET_HOUR = 7; // Reset alle 7:00
```
Modifica il numero (0-23) per cambiare l'ora di reset.

### Personalizzare i colori
I colori sono definiti nelle variabili CSS all'inizio del file (sezione `:root`):
```css
:root {
    --primary: #6366f1;      /* Viola principale */
    --secondary: #ec4899;    /* Rosa secondario */
    --background: #0f172a;   /* Sfondo scuro */
    /* ... altri colori ... */
}
```

## 🔧 Struttura del progetto

```
dominan_dominat/
├── index.html      # Tutto il sito (HTML + CSS + JS in un file)
└── README.md       # Questo file
```

## 💾 Come funziona la persistenza e la sincronizzazione tra dispositivi

- **Scelta utente**: salvata in `localStorage` sul dispositivo corrente.
- **Risposte condivise (Admin)**: per vedere nell'Admin le risposte inviate da **altri dispositivi** (telefoni, PC diversi), è necessario configurare un database condiviso gratuito (Firebase Realtime Database). Senza configurazione, l'Admin mostra solo le risposte salvate sul dispositivo locale.

### Configurare la sincronizzazione tra dispositivi (Firebase - gratuito)

1. Vai su [Firebase Console](https://console.firebase.google.com/) e crea un nuovo progetto gratuito.
2. Nel menu a sinistra apri **Build** → **Realtime Database** → **Crea database**.
3. Scegli la regione (es. `europe-west1`) e avvia in **modalità test** (o imposta regole con lettura/scrittura su `/responses`).
4. Copia l'URL del database (es. `https://tuo-progetto-default-rtdb.europe-west1.firebasedatabase.app`).
5. Apri `index.html`, cerca `FIREBASE_DB_URL` e incolla l'URL:
   ```javascript
   const FIREBASE_DB_URL = 'https://tuo-progetto-default-rtdb.europe-west1.firebasedatabase.app';
   ```
6. Fai commit e push su GitHub: da questo momento tutte le risposte da qualsiasi dispositivo appariranno automaticamente nel pannello Admin.

## 🎨 Personalizzazione

Il sito è tutto in un singolo file `index.html` per facilità di deploy. Puoi modificare:

- Testi e messaggi nell'HTML
- Stili nel blocco `<style>`
- Logica nel blocco `<script>`

## 📱 Responsive

Il sito funziona su:
- Desktop
- Tablet
- Mobile (layout adattivo)

## ⚠️ Note importanti

1. **Password admin**: Cambia la password di default (`admin123`) prima del deploy!
2. **localStorage**: I dati sono salvati nel browser dell'utente. Se l'utente cancella i dati del browser o usa un altro dispositivo/browser, la scelta viene persa.
3. **Privacy**: Nessun dato viene inviato a server esterni. Tutto rimane nel browser dell'utente.
4. **Reset orario**: Il reset alle 7:00 usa l'orario locale del dispositivo dell'utente.

## 🎯 Accesso Admin

1. Clicca il pulsante **"Admin"** in basso a sinistra
2. Inserisci la password (default: `admin123`)
3. Visualizza le statistiche e la lista delle risposte di oggi
4. Clicca "Torna al sito" per tornare alla vista utente

---

Creato per GitHub Pages • Nessun build necessario • Single file deploy
