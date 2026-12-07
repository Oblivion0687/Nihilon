<p align="center"><img src="Nihilon-512.png" width="128" alt="Nihilon"></p>

<h1 align="center">Nihilon</h1>

<p align="center">Un browser per Windows leggero e curato nell'aspetto · A lightweight, good-looking browser for Windows</p>

---

## Italiano

**Nihilon** è un browser per Windows 10 e 11 basato sul motore WebView2 di Microsoft (lo stesso di Edge).

- Temi, colore d'accento, animazioni curate e mod per personalizzare l'aspetto
- Pagina iniziale con sfondi animati, orologio, siti più visitati e meteo
- Poca memoria: le schede che non usi vanno in pausa o si scaricano da sole; Gestione attività con Maiusc+Esc
- Barra laterale con app di messaggistica e lettore musicale
- Estensioni del Chrome Web Store e dei componenti aggiuntivi di Edge
- Schede affiancate, gruppi di schede, sessioni salvate, modalità lettura
- Pannello di Claude (facoltativo: serve [Claude Code](https://claude.com/claude-code) con un proprio abbonamento)

I tuoi dati (cronologia, preferiti, schede) restano sul tuo PC.

### Installazione

1. Scarica `Nihilon-Setup-<versione>.exe` da **Releases** (a destra in questa pagina).
2. Aprilo. Windows può mostrare "Windows ha protetto il PC", perché il file non ha una firma digitale a pagamento:
   clicca **Ulteriori informazioni** › **Esegui comunque**.
3. Non servono permessi di amministratore. Il motore WebView2 è già incluso in Windows 11; su Windows 10, se manca,
   l'installazione ti porta alla pagina di Microsoft per scaricarlo.

Per disinstallare: Impostazioni di Windows › App › Nihilon. Alla fine ti chiede se cancellare anche i tuoi dati.

Per controllare che il file scaricato sia quello originale, confronta il suo codice SHA-256
(PowerShell: `Get-FileHash .\Nihilon-Setup-<versione>.exe`) con quello scritto nella pagina della versione.

---

## English

**Nihilon** is a browser for Windows 10 and 11, built on Microsoft's WebView2 engine (the same as Edge).
The interface is in Italian.

- Themes, accent colour, smooth animations and mods
- Start page with animated backgrounds, clock, top sites and weather
- Low memory use: background tabs pause or unload by themselves; task manager with Shift+Esc
- Sidebar with messaging apps and a music player
- Extensions from the Chrome Web Store and Edge Add-ons
- Split view, tab groups, saved sessions, reader mode
- Optional Claude panel (requires [Claude Code](https://claude.com/claude-code) and your own subscription)

Your data (history, bookmarks, tabs) stays on your PC.

**Install:** download `Nihilon-Setup-<version>.exe` from **Releases** and run it. The file is not code-signed, so
Windows SmartScreen may warn you: click **More info** › **Run anyway**. No administrator rights needed.

---

Nihilon is an independent project. It is not affiliated with Opera, Microsoft, Google or Anthropic.
