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

### Configurare Firebase Authentication e Admin
Nel file `index.html`, nella sezione `CONFIGURATION`:
```javascript
const FIREBASE_CONFIG = {
    apiKey: 'INSERISCI_LA_TUA_API_KEY',
    authDomain: 'dominan-a79a2.firebaseapp.com',
    databaseURL: 'https://dominan-a79a2-default-rtdb.europe-west1.firebasedatabase.app',
    projectId: 'dominan-a79a2'
};

const ADMIN_UID = 'HAYHK1SK41TBRaw74aiWv9DLwH02';
const ADMIN_EMAIL = ''; // Opzionale: email precompilata nel form Admin
```
- Inserisci la `apiKey` della tua Web App Firebase (da **Impostazioni progetto** → **Le tue app**).
- Verifica che `ADMIN_UID` corrisponda all'UID dell'account amministratore su Firebase Authentication.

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

### Configurare la sincronizzazione e sicurezza (Firebase)

1. Vai su [Firebase Console](https://console.firebase.google.com/) nel tuo progetto.
2. In **Authentication** → **Sign-in method**, abilita **Anonimo** (per i visitatori) ed **Email/Password** (per l'Admin).
3. In **Impostazioni progetto** → **Le tue app**, copia la `apiKey` Web e incollala in `FIREBASE_CONFIG.apiKey` dentro `index.html`.
4. Assicurati che `ADMIN_UID` in `index.html` corrisponda al tuo utente Admin in Firebase Authentication.
5. Fai commit e push su GitHub.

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

1. **Sicurezza**: Nessuna password è salvata nel codice; l'accesso Admin usa Firebase Authentication (`signInWithEmailAndPassword`) e verifica `user.uid === ADMIN_UID`.
2. **localStorage**: La scelta personale dell'utente viene salvata anche in `localStorage` per mostrare lo stato al ricaricamento della pagina.
3. **Reset orario**: Il reset alle 7:00 usa l'orario locale del dispositivo dell'utente.

## 🎯 Accesso Admin

1. Clicca il pulsante **"Admin"** in basso a sinistra
2. Accedi con email e password del tuo account Firebase Admin
3. Visualizza le statistiche e la lista delle risposte di oggi
4. Clicca **"Torna al sito"** per tornare alla vista utente o **"Logout"** per uscire e tornare alla sessione anonima

---

Creato per GitHub Pages • Nessun build necessario • Single file deploy
