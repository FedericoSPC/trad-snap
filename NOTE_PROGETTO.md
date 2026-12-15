# Trad Snap — note di progetto

> Nome provvisorio. App per smart glasses che toglie la frizione all'apprendimento linguistico per immersione: traduzione contestuale + spiegazione grammaticale AI di qualsiasi testo visivo, senza mani e senza staccare lo sguardo.

**Posizionamento:** "Language Reactor liberato dallo schermo — con AI contestuale al posto del dizionario, esteso a qualsiasi media fisico o digitale."

**Utente target:** studente intermedio autonomo (A2–B2) che impara per immersione (videogiochi → film/serie → manga → libri, in ordine di difficoltà OCR). Usa già Gemini / Google Lens ma il telefono rompe il flusso. Detesta Anki.

> "Voglio imparare con meno frizione possibile, controllare cosa non si sa quando è necessario e via via smettere di farlo."

---

## Dove gira

- **Online (GitHub Pages, pubblico):** https://federicospc.github.io/trad-snap/ — camera dal vivo + **Gemini** con la chiave dell'utente salvata solo nel browser (scelta automatica del modello Flash stabile più recente).
- **Artifact Claude:** https://claude.ai/artifact/4bxhtp3TehXXC1dfqzhzxp — stessa pagina, usa l'AI di Claude; camera solo tramite foto.

## Stato attuale — Prototipo v0.5

Flusso "come una chat": **cattura → selezione → analisi**.
1. Cattura un'immagine: camera dal vivo (fotogramma), foto o screenshot. La cattura **non** avvia nulla.
2. Trascini sopra la frase o la parola che vuoi capire (oppure "Analizza tutta l'immagine").
3. Al rilascio, **una sola richiesta**: immagine della selezione + prompt di analisi → AI (Gemini Flash fuori da Claude, Claude dentro l'artifact). La risposta arriva in streaming e la pagina mostra il tempo alla prima risposta e quello totale.

Rimossi i residui dell'approccio OCR (trascrizione separata, righe/parole selezionabili, campo testo): la precisione si ottiene con la selezione sull'immagine.

Contenuto dell'analisi (prompt di progetto): traduzione naturale in italiano (con il testo originale sopra), scomposizione pezzo per pezzo con letture (kana + rōmaji o solo kana) e kanji, analisi di grammatica e stile (tono, dialetti, role language), curiosità; breve e fruibile. Livello JLPT N5–N1 per non rispiegare il noto. Cronologia locale con miniatura della selezione.

Gemini: catena di modelli Flash senza "thinking". Diagnosi del 16/12/2026: i Flash più recenti (flash-latest, 3.8) col piano gratuito rispondono spesso 503 "high demand" o restano in coda senza rispondere. La pagina salta un modello dopo 15 s di silenzio o al primo 503/429, lo segna come occupato per 10 minuti e ricorda quello che ha risposto.

---

## Da fare / idee per il futuro

### Lingue
- [ ] **Livelli per lingua**: ogni lingua usa la denominazione della sua certificazione più nota (giapponese JLPT N5–N1, cinese HSK 1–9, coreano TOPIK 1–6, lingue europee CEFR A1–C2…). Nel codice è già un oggetto `LANG` con `levelSys` e `levels`.
- [ ] Generalizzare a altre lingue sorgente (coreano, cinese, inglese, spagnolo…): il prompt è già parametrico su lingua sorgente/destinazione, va adattata la parte "rōmaji" (pinyin, romanizzazione coreana, IPA…).
- [ ] Lingua di spiegazione configurabile (non solo italiano).

### Modello utente / "non rispiegare ciò che so"
- [ ] Profilo di conoscenza persistente: vocaboli/kanji/strutture già visti e "segnati come noti".
- [ ] L'AI salta ciò che l'utente già conosce e si concentra sulle lacune.
- [ ] Bottone "lo so già" su ogni voce della scomposizione.
- [ ] Ripasso leggero e contestuale (NON stile Anki): rivedere le frasi originali nel loro contesto (screenshot + frase).
- [ ] Metrica "sto smettendo di controllare?" — frequenza di consultazione nel tempo come indicatore di progresso.

### Interazione / flusso
- [ ] **Selezione di un fotogramma da un video** (obiettivo dichiarato): stesso flusso, ma la cattura avviene mettendo in pausa un video / lo stream della camera.
- [ ] Verificare sul campo la selezione di singole parole: la segmentazione del browser a volte spezza male (es. なにより → な|により); valutare segmentazione fatta dall'AI durante l'OCR.
- [ ] Gemini gratuito poco affidabile nei picchi (503): valutare piano a pagamento (costo per chiamata molto basso), Flash-Lite, o un altro provider economico come ripiego.
- [ ] Misurare i tempi reali su telefono della v0.3 (obiettivo: prima riga di traduzione entro pochi secondi). Se ancora lenta: chiedere prima solo Testo + Traduzione e caricare la scomposizione su richiesta.
- [ ] (storico) OCR: in v0.2.2 usa il modello "veloce" (senza ragionamento, risposta in pochi secondi) con opzione "accurato". Valutare la qualità del veloce su kanji difficili / manga; se insufficiente, OCR on-device + AI solo per l'analisi.
- [ ] L'analisi usa il modello "default" che ragiona prima di scrivere (10–60 s): troppo per il flusso. Valutare modello veloce per la sola traduzione e analisi completa su richiesta.
- [ ] Problema segnalato v0.1: "il caricamento non funziona" sull'artifact pubblicato — in v0.2 caricamento più robusto e messaggi d'errore espliciti; da riverificare su telefono.
- [ ] Camera live con inquadratura continua (fuori dal sandbox artifact: PWA o app nativa).
- [ ] Gesture di attivazione (su occhiali: tap sulla stanghetta, sguardo fisso, voce "cos'è?").
- [ ] Selezione testo con il dito / puntamento invece del ritaglio.
- [ ] Modalità "solo traduzione" ultra-rapida vs "analisi completa" su richiesta.
- [ ] Lettura ad alta voce della frase (TTS) per la pronuncia.
- [ ] Contesto della scena: sapere che si sta giocando a X / guardando Y per migliorare traduzione e spiegazione dei personaggi.
- [ ] Memoria della sessione: frasi precedenti come contesto (dialoghi).

### OCR / media
- [ ] Ottimizzare per media difficili: furigana, testo verticale (manga), font stilizzati, sottotitoli in movimento.
- [ ] Valutare OCR on-device per latenza (poi AI solo per l'analisi).
- [ ] Gestione riflessi/angolazione su schermi TV.

### Smart glasses (obiettivo finale)
- [ ] Ricerca hardware: occhiali con camera + display (Meta Ray-Ban Display, Even Realities, Brilliant Labs Frame, XREAL, ecc.) e relativi SDK.
- [ ] Layout di risposta per display ridotto: prima la traduzione, poi espansione progressiva.
- [ ] Budget latenza: obiettivo < 2 s dalla gesture alla traduzione (vs 8–10 s del flusso attuale col telefono).

### Hosting / accesso
- [ ] Valutare repository privato + Cloudflare Pages + Cloudflare Access (login via email, gratis fino a 50 utenti) e un Worker che custodisce la chiave Gemini lato server.
- [ ] Confronto costi per chiamata tra modelli (Gemini Flash / Flash-Lite, altri) per la versione gratuita.

### Varie
- [ ] Sincronizzazione cronologia tra dispositivi.
- [ ] Esportazione delle frasi salvate.
- [ ] Nome definitivo del prodotto.
