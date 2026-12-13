# ALPHA PRJCT

**[▶ Apri il sito](https://gabrieleforestieri0912-lab.github.io/Alpha-Prjct/)**

Sito statico (HTML, CSS e JavaScript, senza framework) del programma **ALPHA PRJCT**: allenamento,
alimentazione, integrazione e mindset, con un'area riservata standard e una **Business Room**.

| Accesso | Area standard | Business Room |
| --- | --- | --- |
| ![Pagina di accesso con il campo per il codice](docs/media/accesso.jpg) | ![Home dell'area standard](docs/media/home.jpg) | ![Home della Business Room](docs/media/business.jpg) |

> **English.** ALPHA PRJCT is a static website (plain HTML, CSS and JavaScript) for a training,
> nutrition and mindset programme, with a code-protected member area and a Business Room.
> No build step: serve the folder with `npx serve .` and open `Homepage/access.html`.

## Contenuti

| Cartella | Cosa contiene |
| --- | --- |
| `Homepage/` | Pagine di accesso (`access.html`, `access-business.html`) e home delle due aree |
| `Item/` | Pagine di sezione: informazioni, benefici, percorso di partenza, upgrade, ALPHA PRJCT 30 |
| `WarriorBody/` | Guide su allenamento, schede (`p1`–`p5`), macro, integratori e mentalità |
| `Courses/` | Corsi di mindset e personal brand, pagine di videochiamata |
| `Services/` | Pacchetti Deluxe, Elite e Business |
| `Source/` | Fogli di stile e script di accesso |
| `Asset/` | Immagini, video e favicon |

## Installazione e avvio

Requisiti: un browser moderno e **Node.js 18+** oppure **Python 3** per il server locale.

```powershell
git clone https://github.com/gabrieleforestieri0912-lab/Alpha-Prjct.git
cd Alpha-Prjct
npx serve .
```

In alternativa a `npx serve .`: `python -m http.server 8000`.

Poi apri `http://localhost:3000/Homepage/access.html` (con Python: `http://localhost:8000/Homepage/access.html`).
Serve un server locale perché gli script di accesso sono moduli ES, che il browser non carica da `file://`.

Il sito non ha passaggi di build: per pubblicarlo basta caricare la cartella su un hosting statico
(GitHub Pages, Netlify, Vercel).

## Accesso alle aree riservate

`access.html` e `access-business.html` chiedono un codice. Lo script ne calcola l'hash SHA-256 e lo
confronta con quello in `Source/env-config.js`; se coincide, salva il permesso in `sessionStorage`
e apre la home dell'area.

Per cambiare il codice, calcola l'hash del nuovo codice e sostituiscilo in `Source/env-config.js`:

```powershell
node -e "console.log(require('crypto').createHash('sha256').update('NUOVO-CODICE').digest('hex'))"
```

**Limite:** il controllo avviene tutto nel browser, quindi protegge dalla navigazione casuale ma non
da chi legge il codice sorgente. Il branch `claude/pensive-bohr-c6doz2` contiene una migrazione a
Next.js che verifica i codici sul server.

## Licenza

Rilasciato sotto licenza **MIT**. Vedi [LICENSE](LICENSE).
