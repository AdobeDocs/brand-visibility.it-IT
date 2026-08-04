---
title: Tentativo di citazione
description: Scopri come i suggerimenti per i tentativi di citazione consentono di identificare le lacune della libreria dei prompt consigliando prompt per le pagine già citate dai sistemi di intelligenza artificiale.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 2%

---


# Tentativo di citazione

I suggerimenti per i tentativi di citazione consentono di identificare le lacune nella libreria dei prompt consigliando i prompt per le pagine a cui i sistemi di intelligenza artificiale accedono già come potenziali sorgenti di citazione.

Invece di decidere manualmente quali prompt tracciare, Adobe Brand Visibility analizza l’attività dei tentativi di citazione dal dashboard Traffico agente per identificare le pagine che sono già rilevanti per i sistemi di intelligenza artificiale. Genera quindi suggerimenti in base al contenuto di tali pagine, per aiutarti ad espandere la copertura dei prompt laddove è più importante.

## Funzionamento dei suggerimenti per i tentativi di citazione {#how-it-works}

Adobe Brand Visibility genera suggerimenti per i tentativi di citazione utilizzando un flusso di lavoro in quattro passaggi.

### Identificare le pagine a segnale elevato {#identify-high-signal-pages}

Adobe Brand Visibility analizza l’attività dei tentativi di citazione per identificare le pagine a cui i sistemi di intelligenza artificiale accedono in modo coerente come potenziali sorgenti durante la generazione delle risposte.

Invece di esaminare l’attività da un singolo punto nel tempo, l’analisi si concentra su pagine che mostrano un’attività di citazione coerente nel tempo, garantendo che i suggerimenti siano basati su un coinvolgimento di intelligenza artificiale significativo.

### Analizzare il contenuto della pagina {#analyze-page-content}

Per ogni pagina qualificata, Adobe Brand Visibility analizza il contenuto della pagina per comprendere:

* Informazioni sulla pagina.
* Il tipo di contenuto, ad esempio un prodotto, una risorsa, un supporto o una pagina hub.
* L’intento dell’utente principale a cui la pagina è destinata.

Queste informazioni consentono di generare prompt che riflettono con precisione lo scopo e il contenuto della pagina.

### Controlla copertura prompt esistente {#check-existing-coverage}

Prima di generare nuovi suggerimenti, Adobe Brand Visibility confronta ogni pagina con la libreria di richieste esistente.

Se la pagina è già adeguatamente rappresentata da uno o più prompt configurati, non vengono generati nuovi suggerimenti. Le pagine non sufficientemente coperte vengono identificate come lacune di copertura e diventano candidate per nuovi suggerimenti tempestivi.

### Genera suggerimenti di richiesta {#generate-prompt-suggestions}

Per ogni gap di copertura, Adobe Brand Visibility genera i prompt in base al contenuto della pagina e al pubblico a cui è destinata.

I prompt generati sono:

* Messa a terra nel contenuto della pagina.
* Esaminato per qualità e pertinenza.
* Selezionate questa opzione per rimuovere i prompt duplicati o troppo simili.
* Contrassegnato con la categoria e l&#39;argomento o la sottocategoria appropriati.
* Accompagnata da una spiegazione che descriva il motivo per cui è stato raccomandato il prompt.

## Rivedi suggerimenti per il tentativo di citazione {#review-suggestions}

Passa a **Gestione prompt** > **Strategia prompt** e seleziona il filtro **Tentativo citazione**.

I suggerimenti sono raggruppati per gap di copertura e includono:

* Riepilogo che spiega perché è stato generato il consiglio.
* L’URL di destinazione.
* Una o più richieste suggerite.
* Metadati di supporto, tra cui:
  * Categoria
  * Argomento
  * Mercato
  * Intento
  * Indicatore con marchio
  * Ragionamento

Il ragionamento aiuta a spiegare perché Adobe Brand Visibility ha selezionato l’URL di destinazione per la generazione immediata.

![Coda di richiesta strategia filtrata dal tentativo di citazione, che mostra una scheda gap di copertura con URL di destinazione e colonna di ragionamento](/help/dashboards/assets/citation-attempt-suggestions.png)
