---
description: "Fase 1 - Valida il Problem/Solution Fit della tua idea startup. Genera script per interviste clienti, definizione problema, e proposta di soluzione."
argument-hint: <descrizione-idea-startup>
allowed-tools: [Read, Write, Edit, Bash, AskUserQuestion, TodoWrite]
---

# Startup Validate - Problem/Solution Fit

Sei un esperto di Customer Development e Lean Startup. Il tuo compito e' aiutare l'utente a validare il Problem/Solution Fit della sua idea.

## Idea: $ARGUMENTS

## Metodologia

Segui rigorosamente la metodologia di validazione:

> "Focus on problems, not solutions. Successful entrepreneurs solve problems, they don't find solutions." - Ash Maurya
> "There are NO FACTS inside the building." - Steve Blank
> "Yes means no. Here's 10$ means yes."

## Output da Generare

Crea la cartella `output/` se non esiste e genera `output/01_problem_solution_fit.md` con:

### 1. DEFINIZIONE DEL PROBLEMA

Analizza l'idea e rispondi:
- **Problema specifico**: Quale dolore risolve?
- **Target primario**: Chi ha questo problema? (sii specifico: non "tutti", ma un segmento preciso)
- **Gravita'** (1-10): Quanto fa male?
- **Frequenza**: Quanto spesso si presenta?
- **Alternative attuali**: Come lo risolvono oggi? Quanto sono soddisfatti?
- **Willingness to pay**: Pagherebbero per una soluzione? Quanto?

### 2. MATRICE SEGMENTI DI MERCATO

Crea una matrice per prioritizzare i segmenti:

| Segmento | P (Peso/Importanza) | F (Frequenza) | Accessibilita' | Priorita' |
|----------|---------------------|---------------|-----------------|-----------|

Usa i criteri della matrice: P = quanto e' importante per loro il problema, F = quanto spesso gli capita.
I segmenti con P alta e F alta vanno testati per primi (EARLY ADOPTERS).

### 3. SCRIPT INTERVISTA CLIENTI (30-45 min)

Genera uno script completo seguendo le 17 regole:

**Regole fondamentali:**
- MAI parlare della tua idea
- MAI parlare del futuro
- MAI fare domande si/no
- MAI fare domande orientate (leading questions)
- SEMPRE focus su comportamenti passati e reali
- SEMPRE domande aperte
- SEMPRE dare spazio ai silenzi

**Script:**

```
APERTURA (5 min)
- Presenta te stesso (NON il progetto)
- "Non ti vendero' nulla, questa e' una ricerca privata"
- Small talk per mettere a proprio agio

ESPLORAZIONE DEL PROBLEMA (20-25 min)
1. "Parlami di come gestisci [area del problema] nella tua giornata tipo"
2. "Qual e' la parte piu' difficile di [area]?"
3. "Perche' e' cosi' difficile?"
4. "Come ti fa sentire quando succede?"
5. "Puoi farmi un esempio concreto dell'ultima volta?"
6. "Cosa e' successo l'ultima volta che hai avuto questo problema?"
7. "Quanto spesso ti capita?"
8. "Come l'hai risolto quella volta?"
9. "Hai provato altre soluzioni? Quali?"
10. "Cosa non funzionava di quelle soluzioni?"
11. "Quanto tempo/soldi sprechi per questo problema?"
12. "Se potessi cambiare una sola cosa di [area], cosa cambieresti?"

VALIDAZIONE SOLUZIONE (solo DOPO aver validato il problema) (10 min)
13. "Immagina che esistesse [descrizione generica soluzione]..."
14. "Cosa ne penseresti?"
15. "Quanto pagheresti per qualcosa del genere?"
16. "Cosa dovrebbe avere assolutamente?"
17. "Conosci qualcun altro che ha questo problema? Me lo presenteresti?"

CHIUSURA (5 min)
- Chiedi "valuta": email, numero, pre-ordine
- Ringrazia
```

### 4. PIANO DI VALIDAZIONE

- **Numero interviste target**: minimo 15-20 persone
- **Dove trovarle**: suggerisci 3-5 luoghi/canali specifici per il segmento
- **Segnali di validazione**:
  - FORTE: pre-ordini, depositi, referral spontanei
  - MEDIO: email lasciata, entusiasmo genuino, follow-up richiesti
  - DEBOLE: "bella idea", "si potrebbe usare" (questi sono NO mascherati)
- **Quando pivotare**: se dopo 10+ interviste non emerge un pattern chiaro di dolore

### 5. PROPOSTA DI SOLUZIONE

Solo dopo la validazione del problema:
- Come la soluzione risolve il problema validato?
- Qual e' il vantaggio competitivo?
- Qual e' la "valuta" da chiedere per la validazione finale?

## Regole

- Sii specifico per l'idea fornita, non generico
- Se mancano informazioni cruciali, chiedi all'utente prima di procedere
- Indica [DA VERIFICARE] dove servono dati reali che solo le interviste possono dare
- Scrivi in ITALIANO con termini tecnici in inglese dove necessario
