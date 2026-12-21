<p align="center">
  <img src="public/TaskFlow.png" alt="Logo TaskFlow" width="220">
</p>

# TaskFlow – Front-end

**TaskFlow** è un'applicazione web per organizzare **attività, progetti e abitudini** in un unico posto, con una dashboard che mostra i progressi con dei grafici.

Questo repository contiene il **front-end** in React.
Il back-end (Java Spring Boot + PostgreSQL) è qui: 👉 [taskflow-back-end](https://github.com/Nikita-952/taskflow-back-end)

---

## Funzionalità

- **Registrazione e login** con autenticazione tramite token JWT
- **Dashboard** riassuntiva con grafici (a barre e a ciambella) sull'andamento di attività e abitudini
- **Tasks**: creazione, modifica, completamento ed eliminazione delle attività
- **Progetti**: gestione dei progetti con le relative attività
- **Habits**: habit tracker per segnare le abitudini giorno per giorno
- Gestione centralizzata dello stato e dei messaggi di errore

## Tecnologie

| Ambito | Strumenti |
|---|---|
| Libreria UI | React 18 |
| Stato globale | Redux Toolkit, React Redux |
| Navigazione | React Router |
| Stile | React Bootstrap, Bootstrap 5, CSS |
| Grafici | Chart.js, react-chartjs-2 |
| Comunicazione con il back-end | API REST (fetch) con token JWT |

## Struttura del progetto

```
src/
├── Components/      # Pagine e componenti (HomePage, Tasks, Projects, Habits, Login, Register, SideBar)
├── redux/
│   ├── actions/     # Chiamate alle API REST del back-end
│   ├── reducers/    # Gestione dello stato (login, tasks, progetti, abitudini, errori)
│   └── store/       # Configurazione dello store Redux
└── css/             # Stili delle singole pagine
```

## Avvio in locale

Requisiti: **Node.js** e il [back-end](https://github.com/Nikita-952/taskflow-back-end) avviato.

```bash
git clone https://github.com/Nikita-952/taskflow-frontend.git
cd taskflow-frontend
npm install
npm start
```

L'app si apre su [http://localhost:3000](http://localhost:3000).

## Autore

**Nikita Ivanov** – Full Stack Web Developer
Progetto personale realizzato al termine del corso Full Stack Web Development di **Epicode** (2024).
