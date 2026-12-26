# AI HUB — Installazione su iPhone

## Pubblicazione della demo
La demo va pubblicata tramite GitHub Pages usando il branch `test-ai-hub`, senza unire le modifiche a `main`.

1. Apri il repository `demecosharon-bot/ai-hub-demo` su GitHub.
2. Entra in Settings → Pages.
3. In Build and deployment scegli Deploy from a branch.
4. Seleziona il branch `test-ai-hub` e la cartella `/(root)`.
5. Salva e attendi il completamento della pubblicazione.

L'indirizzo atteso è:
`https://demecosharon-bot.github.io/ai-hub-demo/`

Non considerare il sito pubblicato finché l'indirizzo non si apre correttamente in Safari.

## Installazione su iPhone
1. Apri l'indirizzo pubblicato con Safari su iPhone.
2. Tocca Condividi.
3. Seleziona Aggiungi alla schermata Home.
4. Se disponibile, attiva Apri come app web.
5. Tocca Aggiungi.

## Limiti della demo
- Le risposte di ChatGPT, Claude e Gemini sono simulate.
- Non vengono effettuate chiamate API e non servono chiavi.
- L'installazione PWA non crea un'app nativa distribuita su App Store.
- Il service worker permette di conservare la struttura della demo per l'uso offline dopo il primo caricamento.
