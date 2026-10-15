---
title: Tentativo di citazione
description: Scopri come i suggerimenti “Tentativo di citazione” ti aiutano a colmare eventuali lacune nella Libreria di prompt, consigliando dei prompt per le pagine che vengono già citate dai sistemi IA.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 100%
---

# Tentativo di citazione

I suggerimenti “Tentativo di citazione” ti aiutano a colmare eventuali lacune nella Libreria di prompt, consigliando dei prompt per le pagine a cui i sistemi IA accedono già come potenziali fonti di citazione.

Anziché decidere manualmente i prompt da tracciare, Adobe Brand Visibility analizza le attività di tentativi di citazione dalla dashboard Traffico da IA agentica per individuare le pagine che sono già rilevanti per i sistemi IA. Genera quindi suggerimenti in base al contenuto di tali pagine, aiutandoti a espandere la copertura dei prompt dove è maggiormente importante.

## Come funzionano i suggerimenti “Tentativo di citazione” {#how-it-works}

Adobe Brand Visibility genera i suggerimenti “Tentativo di citazione” utilizzando un flusso di lavoro in quattro fasi.

### Identificazione delle pagine con segnale elevato {#identify-high-signal-pages}

Adobe Brand Visibility analizza le attività di tentativi di citazione per identificare le pagine a cui i sistemi IA accedono regolarmente come possibili fonti durante la generazione delle risposte.

Anziché esaminare l’attività partendo da un dato momento, l’analisi si concentra su pagine che mostrano un’attività di citazione costante nel tempo, affinché i suggerimenti siano basati su un coinvolgimento IA significativo.

### Analisi dei contenuti della pagina {#analyze-page-content}

Per ciascuna pagina idonea, Adobe Brand Visibility analizza i contenuti della pagina per capire:

* Argomento trattato nella pagina.
* Il tipo di contenuto, ad esempio un prodotto, una risorsa, un supporto o una pagina hub.
* L’intento dell’utente principale a cui la pagina deve dare una risposta.

Queste informazioni consentono di generare prompt che riflettono in modo accurato lo scopo e i contenuti della pagina.

### Controllo della copertura esistente del prompt {#check-existing-coverage}

Prima di generare nuovi suggerimenti, Adobe Brand Visibility confronta ogni pagina con la tua Libreria dei prompt esistente.

Se la pagina è già adeguatamente rappresentata da uno o più prompt configurati, non vengono generati nuovi suggerimenti. Le pagine non sufficientemente coperte vengono identificate come lacune di copertura e diventano candidate per nuovi suggerimenti di prompt.

### Generazione di suggerimenti di prompt {#generate-prompt-suggestions}

Per ciascuna lacuna di copertura, Adobe Brand Visibility genera i prompt in base al contenuto della pagina e al pubblico a cui è destinata.

I prompt generati sono:

* Basati sui contenuti della pagina.
* Rivisti a fini di qualità e pertinenza.
* Controllati per rimuovere i prompt duplicati o troppo simili.
* Contrassegnati con la categoria e l’argomento o la sottocategoria appropriati.
* Corredati di una spiegazione del motivo per cui il prompt è stato consigliato.

## Revisione dei suggerimenti “Tentativo di citazione” {#review-suggestions}

Passa a **Gestione dei prompt** > **Strategia dei prompt** e seleziona il filtro **Tentativo citazione**.

I suggerimenti sono raggruppati in base alle lacune di copertura e includono:

* Un riepilogo che spiega perché è stato generato il consiglio.
* L’URL di destinazione.
* Uno o più prompt suggeriti.
* Metadati di supporto, tra cui:
  * Categoria
  * Argomento
  * Mercato
  * Intento
  * Indicatore con marchio
  * Ragionamento

Il ragionamento aiuta a spiegare perché Adobe Brand Visibility ha selezionato l’URL di destinazione per la generazione del prompt.

![Coda della Strategia dei prompt filtrata in base al Tentativo di citazione, con una scheda “lacune di copertura” contenente l’URL di destinazione e la colonna del ragionamento](/help/dashboards/assets/citation-attempt-suggestions.png)
