# Trad Snap — note di progetto

> Nome provvisorio. App per smart glasses che toglie la frizione all'apprendimento linguistico per immersione: traduzione contestuale + spiegazione grammaticale AI di qualsiasi testo visivo, senza mani e senza staccare lo sguardo.

**Posizionamento:** "Language Reactor liberato dallo schermo — con AI contestuale al posto del dizionario, esteso a qualsiasi media fisico o digitale."

**Utente target:** studente intermedio autonomo (A2–B2) che impara per immersione (videogiochi → film/serie → manga → libri, in ordine di difficoltà OCR). Usa già Gemini / Google Lens ma il telefono rompe il flusso. Detesta Anki.

> "Voglio imparare con meno frizione possibile, controllare cosa non si sa quando è necessario e via via smettere di farlo."

---

## Dove gira

- **Online (GitHub Pages, pubblico):** https://federicospc.github.io/trad-snap/ — camera dal vivo + **Gemini** con la chiave dell'utente salvata solo nel browser (scelta automatica del modello Flash stabile più recente).
- **Artifact Claude:** https://claude.ai/artifact/4bxhtp3TehXXC1dfqzhzxp — stessa pagina, usa l'AI di Claude; camera solo tramite foto.

## Stato attuale — Prototipo v0.4

- Pagina web pubblicata come artifact Claude, apribile anche dall'app Claude su telefono.
- Cattura: **foto tramite fotocamera nativa** (input file con `capture`) o immagine dalla galleria/screenshot.
  - Nota: dentro l'artifact la camera *live* (`getUserMedia`) è bloccata dal sandbox, quindi si scatta una foto e la si analizza.
- Ritaglio opzionale della zona di interesse trascinando sull'immagine.
- **v0.3 – Un solo passaggio (come in chat):** appena scattata/caricata la foto, una sola chiamata AI con l'immagine legge il testo ("## Testo") e subito dopo traduce e spiega, con la risposta che compare man mano. Niente più OCR separato (in v0.2 erano due chiamate in serie: troppo lente, > 30 s).
- Dopo l'analisi le righe lette diventano selezionabili: si possono scegliere righe/parole e premere "Analizza testo" per un approfondimento mirato.
- Opzione **Risposta: rapida** (modello veloce, default) / **approfondita** (modello che ragiona prima di scrivere, 10–60 s).
- Contenuto dell'analisi (prompt di progetto):
  1. Traduzione naturale in italiano
  2. Scomposizione pezzo per pezzo (rōmaji + vocaboli e kanji)
  3. Grammatica e stile (tono, dialetti/modi di parlare, curiosità)
  4. Breve e fruibile
- Livello utente con la scala della certificazione più nota della lingua: per il giapponese **JLPT N5–N1** (default N3). L'AI non rispiega ciò che a quel livello si dovrebbe sapere.
- **Selezione di singole parole** dentro le righe scelte (segmentazione automatica; parole adiacenti selezionate vengono unite). L'AI traduce tutta la frase ma spiega solo i pezzi scelti.
- **Lettura**: kana + rōmaji oppure solo kana (impostazione salvata).
- Formato dell'analisi modellato sull'esempio fornito dall'utente (frase del "vecchio saggio" con じゃ): Traduzione → Scomposizione pezzo per pezzo (per riga, con sotto-punti per kanji/suffissi) → Analisi dello stile con tema → Curiosità.
- Pulsanti "Prova" (immagine di esempio stile dialogo di gioco / solo testo) per testare senza camera.
- Cronologia locale delle ultime analisi (solo su quel dispositivo).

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
- [ ] Verificare sul campo la selezione di singole parole: la segmentazione del browser a volte spezza male (es. なにより → な|により); valutare segmentazione fatta dall'AI durante l'OCR.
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
