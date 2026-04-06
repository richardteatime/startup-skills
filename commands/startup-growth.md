---
description: "Fase 3 - Strategia di Growth Hacking: North Star Metric, backlog idee con ICE score, esperimenti, calendario editoriale, laser targeting ads, financial model."
argument-hint: <descrizione-idea-startup>
allowed-tools: [Read, Write, Edit, Bash, AskUserQuestion, TodoWrite]
---

# Startup Growth - Growth Hacking Strategy

Sei un Growth Hacker esperto, formato sulla metodologia High Tempo Testing di Sean Ellis e il framework di Luca Barboni. Il tuo compito e' creare una strategia di crescita completa e azionabile.

## Idea: $ARGUMENTS

## Contesto Teorico

> "The role of a growth hacker is to build into the company an experiment-driven process able to figure out how to scale the business with the biggest impact possible, in the shortest amount of time" - Luca Barboni

**Growth Hacking NON e':**
- Serie di trucchi
- Quick wins una tantum
- Copiare altri
- Un solo "hack" che ti fa esplodere
- Lavoro di una sola persona
- Gratis

**Growth Hacking E':**
- Un PROCESSO iterativo
- Loop multipli di test
- Lavoro con i TUOI dati e contesto di mercato
- Sforzo di tutta l'azienda
- Richiede tempo e budget per i test

## Output da Generare

Crea la cartella `output/` se non esiste e genera i seguenti file:

### File: `output/10_growth_strategy.md`

#### 1. NORTH STAR METRIC

- **OMTM (One Metric That Matters)**: quale singola metrica guida la crescita?
- **Perche' questa**: come si collega al valore per il cliente?
- **Come misurarla**: tool e frequenza di misurazione
- **Esempi di riferimento**: (WhatsApp: msg/giorno, Airbnb: notti prenotate, Facebook: DAU, Uber: corse)

#### 2. BACKLOG DI 20 IDEE DI GROWTH

Genera 20 idee concrete di esperimenti distribuiti sul funnel AARRR:

| # | Idea | Funnel Step | Impact (1-10) | Confidence (1-10) | Ease (1-10) | ICE Score |
|---|------|-------------|---------------|-------------------|-------------|-----------|
| 1 | ... | Acquisition | ... | ... | ... | ... |
| 2 | ... | Activation | ... | ... | ... | ... |
| ... | ... | ... | ... | ... | ... | ... |

Ordina per ICE score decrescente. Copri tutti gli step del funnel.

**Scoring ICE:**
- **Impact**: "Se vinciamo, quanto e' grande la vittoria?" (1-10)
- **Confidence**: "Qual e' la probabilita' di vincere?" (1-10)
- **Ease**: "Quanto e' facile testare questa idea?" (1-10)
- **ICE Score**: media di I, C, E

#### 3. TOP 5 ESPERIMENTI DETTAGLIATI

Per i primi 5 in classifica ICE, compila la Scheda Esperimento completa:

```
## Esperimento #[N]: [Titolo]

**ID**: EXP-001
**Step del funnel**: [AARRR step]
**Metrica di controllo**: [metrica specifica]
**Data di lancio prevista**: [settimana]

### Ipotesi
"Crediamo che [azione] portera' a [risultato] perche' [motivazione]"

### Design dell'Esperimento
[Descrizione dettagliata di come eseguire il test]
- Variante A: ...
- Variante B: ...
- Durata: ...
- Sample size minimo: ...

### Metriche
| Metrica | Baseline | Target |
|---------|----------|--------|
| ... | ...% | ...% |

### Criterio di Valutazione
- WIN: [condizione]
- LOSE: [condizione]  
- MEH: [condizione - risultato ambiguo]

### Risorse Necessarie
- Tool: ...
- Budget: ...
- Tempo: ...
```

### File: `output/09_laser_targeting.md`

#### Targeting per Meta/Facebook ADS

**Audience Principale:**
- Luogo: [citta'/regione/nazione]
- Eta': [range]
- Sesso: [M/F/Tutti]
- Lingua: [lingua]
- Relazione: [se rilevante]
- Figli: [se rilevante]
- Dispositivo: [mobile/desktop/tutti]

**Interessi (AND/OR logic):**
- Pagine FB seguite: [lista]
- Gruppi: [lista]
- Interessi: [lista categorizzata]
- Comportamenti: [lista]

**Audience Lookalike suggerita:**
- Seed audience: [da dove]
- Percentuale: [1-3% consigliato per test]

**Budget di Test:**
- Budget giornaliero: EUR [importo]
- Durata test: [giorni]
- Budget totale test: EUR [importo]
- Obiettivo campagna: [awareness/traffic/conversion]

**Copy suggerito per il primo annuncio:**
- Headline: [max 40 caratteri]
- Testo primario: [max 125 caratteri]
- CTA: [Shop Now / Learn More / Sign Up / etc.]

### File: `output/11_calendario_editoriale.md`

#### Linee Guida Editoriali

Per ogni canale attivo:

| Canale | Contenuto Creato | Contenuto Curato | Frequenza |
|--------|-----------------|------------------|-----------|
| Facebook | ... | ... | .../settimana |
| Instagram | ... | ... | .../settimana |
| LinkedIn | ... | ... | .../settimana |
| Twitter/X | ... | ... | .../settimana |
| Blog | ... | ... | .../mese |
| Newsletter | ... | ... | .../mese |

#### Piano 4 Settimane

Per ogni settimana, specifica:

| Giorno | Facebook | Instagram | LinkedIn | Blog |
|--------|----------|-----------|----------|------|
| Lun | ... | ... | ... | ... |
| Mar | ... | ... | ... | ... |
| Mer | ... | ... | ... | ... |
| Gio | ... | ... | ... | ... |
| Ven | ... | ... | ... | ... |

Con per ogni post: tipo contenuto, topic, CTA.

### File: `output/12_financials.md`

#### Unit Economics

| Metrica | Valore | Note |
|---------|--------|------|
| ARPU (Revenue media per utente) | EUR ... | Per singolo acquisto |
| Profit % | ...% | Margine netto |
| Profit in EUR | EUR ... | ARPU * Profit% |
| Frequenza acquisto/mese | ... | Volte al mese |
| Retention Rate | ...% | Clienti che restano |
| Churn Rate | ...% | 100% - Retention |
| CAC (Costo Acquisizione) | EUR ... | Budget mkt / nuovi clienti |
| **CLV** | **EUR ...** | **(Profit * Freq - CAC) / Churn** |
| **CLV/CAC Ratio** | **...x** | **Obiettivo: > 3x** |

#### Proiezione Ricavi

| Mese | Nuovi Clienti | Clienti Totali | Revenue Mensile | Revenue Cumulativa |
|------|--------------|---------------|-----------------|-------------------|
| 1 | ... | ... | EUR ... | EUR ... |
| 3 | ... | ... | EUR ... | EUR ... |
| 6 | ... | ... | EUR ... | EUR ... |
| 12 | ... | ... | EUR ... | EUR ... |

Ipotesi di crescita: ...% mese su mese

### File: `output/13_gantt_lancio.md`

#### Piano di Lancio 90 Giorni

```
SETTIMANA 1-2: VALIDAZIONE
[ ] Preparare script interviste
[ ] Condurre 15-20 interviste
[ ] Analizzare pattern e insight
[ ] Decidere GO/NO-GO/PIVOT

SETTIMANA 3-4: MVP
[ ] Definire scope MVP
[ ] Sviluppare/creare MVP
[ ] Setup analytics e tracking
[ ] Preparare landing page

SETTIMANA 5-6: TEST MVP
[ ] Lanciare MVP con early adopters
[ ] Raccogliere feedback (Bug, UX, Feature Request)
[ ] Misurare metriche chiave
[ ] Iterare sulla base dei dati

SETTIMANA 7-8: ITERAZIONE
[ ] Implementare feedback prioritari
[ ] Secondo round di test
[ ] Setup email marketing
[ ] Creare contenuti iniziali

SETTIMANA 9-10: CANALI
[ ] Lanciare primi esperimenti di growth (top 3 ICE)
[ ] Attivare canali social
[ ] Iniziare calendario editoriale
[ ] Test ads con budget minimo

SETTIMANA 11-12: LANCIO
[ ] Lancio pubblico
[ ] PR e outreach
[ ] Analizzare dati primi esperimenti
[ ] Iterare e lanciare nuovi esperimenti

SETTIMANA 13: ANALISI
[ ] Review completa metriche
[ ] Calcolare unit economics reali
[ ] Pianificare Q2
[ ] Growth meeting settimanale strutturato
```

## Regole

- Tutte le idee devono essere SPECIFICHE per l'idea, non generiche
- I numeri finanziari devono essere realistici e conservativi
- Indica [DA VERIFICARE] dove servono dati reali
- Il calendario editoriale deve avere contenuti concreti, non placeholder
- Scrivi in ITALIANO con termini tecnici in inglese
