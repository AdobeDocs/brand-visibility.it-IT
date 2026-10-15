---
title: Aggiungere riepiloghi delle trascrizioni multimediali
description: Scopri come Adobe Brand Visibility identifica le pagine in cui le informazioni chiave sono incorporate in un video (e non come testo leggibile dal sistema) e come rivedere e implementare i riepiloghi delle trascrizioni generati dall’IA con l’ottimizzazione nella rete edge.
feature: Opportunities
autotag-review: '2026-07-15T16:47:13.112Z'
TQID: 'https://experienceleague.adobe.com/lsMTVS4cFaGnhZonULQE4MB31bMdkzxoKA62o4IBcz0'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '779'
ht-degree: 100%
---

# Aggiungere riepiloghi delle trascrizioni multimediali

>[!NOTE]
>
> **Accesso anticipato:** l’opportunità Aggiungi riepiloghi delle trascrizioni multimediali è disponibile in Accesso anticipato. La disponibilità, l’idoneità e le parti del flusso di lavoro possono cambiare con il progredire della funzionalità. Se hai domande sull’accesso, contatta il team Adobe Account.

L’opportunità Aggiungi riepiloghi delle trascrizioni multimediali identifica le pagine in cui informazioni importanti si trovano all’interno di video o altri file multimediali senza trascrizioni o brevi riepiloghi testuali che gli agenti IA possono leggere. Introduce **riepiloghi delle trascrizioni generati dall’IA** basati sul contesto dei file multimediali e della pagina circostante. Consente di recuperare informazioni chiave sul brand che altrimenti verrebbero perse rendendo i contenuti multimediali comprensibili agli agenti IA.

Per ciascun URL interessato, puoi rivedere la **patch di contenuto** proposta, i dettagli di **implementazione** (ad esempio, il selettore CSS e l’operazione target) e la **base logica**, quindi implementarla con l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md) in modo che il traffico da IA agentica riceva l’HTML arricchito senza la necessità di apportare modifiche nel sistema per la gestione dei contenuti (CMS).

## Come corregge il problema

Le correzioni vengono applicate utilizzando l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md), che:

- Fornisce agli agenti IA una istantanea HTML con pre-rendering.
- Arricchisce la pagina con il testo di riepilogo della trascrizione nell’HTML recuperato, ad esempio, vicino al video in linea pertinente.
- Funziona a livello CDN, nessuna modifica CMS.
- È riservata esclusivamente all’IA: nessun impatto sui visitatori umani o sui bot SEO.
- Si implementa in pochi minuti ed è **completamente reversibile** dall’interfaccia di Adobe Brand Visibility.

## Come funziona

Adobe Brand Visibility segnala le pagine con traffico elevato in cui sono incorporati dei file multimediali privi di testo che possa essere letto da un sistema, in base alla configurazione e alla struttura della pagina. Gli URL interessati vengono visualizzati nella tabella **URL con suggerimenti** della scheda **Suggerimenti correnti**, in cui puoi espandere una riga per esaminare ogni **patch di contenuto**, la relativa modalità di applicazione e il motivo per cui è consigliabile.

Per ciascuna pagina, sono disponibili:

**Riepilogo di file multimediali**: riepiloghi strutturati derivati dai contenuti video.
**Anteprima**: confronto tra la pagina prima e dopo.

![URL con suggerimenti in Suggerimenti correnti, riga espansa con patch di contenuto, dettagli di implementazione e base logica](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-expand.png)

Nella tabella **URL con suggerimenti** sono elencate le pagine in cui la trascrizione o il testo di riepilogo faciliterebbero l’individuazione agentica. I suggerimenti sono organizzati in: **Suggerimenti correnti**, **Suggerimenti risolti** e **Suggerimenti ignorati**. Per ciascun URL è possibile:

- **Espandere la riga** per visualizzare il testo **Patch di contenuto**, i dettagli di **Implementazione**, inclusa l’operazione DOM pianificata e il selettore CSS, e la **base logica** della modifica.
- **Visualizzare l’anteprima** del confronto prima e dopo per il traffico da IA agentica.
- **Contrassegnare come risolto** se hai gestito l’opportunità all’esterno di Adobe Brand Visibility.
- **Ignorare** i suggerimenti non pertinenti.

Puoi modificare il testo della patch dalla riga se supportato (controllo matita), e utilizzare le caselle di controllo delle righe per selezionare l’elemento da implementare. Il piè di pagina mostra il numero di elementi selezionati e fornisce le opzioni **Contrassegna come risolto**, **Ignora suggerimenti** e **Implementa ottimizzazioni**.

### Implementazione dell’ottimizzazione

Quando è tutto pronto per la pubblicazione nella rete edge, fai clic su **Implementa ottimizzazioni**. Nella finestra di dialogo **Implementa nella rete edge** sono elencati gli URL, i selettori e le operazioni che stai per eseguire. Rivedi l’elenco, quindi scegli **Implementa** o **Annulla**.

![Finestra di dialogo Implementa nella rete edge per le patch di contenuti di riepilogo delle trascrizioni multimediali](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-deploy-dialog.png)

Una volta completata correttamente l’implementazione, **Implementazione completata** conferma il numero di ottimizzazioni eseguite. Chiudi la finestra di dialogo e apri **Suggerimenti risolti** per verificare lo stato.

![Conferma dell’implementazione completata](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-deploy-confirm.png)

>[!NOTE]
>
> Per implementare le ottimizzazioni, deve essere stato completato il processo di onboarding della funzionalità di ottimizzazione nella rete edge. Se non hai ancora effettuato l’onboarding, facendo clic su **Implementa ottimizzazioni** ti consentirà di passare al processo di onboarding. Per informazioni complete su come funziona l’ottimizzazione nella rete edge, sui provider CDN supportati e sul processo di onboarding, consulta la pagina [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md).

### Suggerimenti risolti e visualizzazione live

In **Suggerimenti risolti**, gli URL implementati mostrano **Ottimizzato** nella colonna dello stato. Espandi una riga per rivedere la **Patch di contenuto** attiva, i dettagli di **Implementazione** e la **Base logica**. Puoi inoltre utilizzare **Dettagli** per l’analisi o **Visualizza live**, se disponibile, per verificare il traffico da IA agentica ricevuto.

![Suggerimenti risolti con stato Ottimizzato, Patch di contenuto espanso e Rollback](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-fixed.png)

Per eseguire il rollback in blocco, seleziona le righe ottimizzate utilizzando le caselle di controllo, quindi utilizza **Rollback** nell’intestazione.

![Suggerimenti risolti con righe selezionate prima del rollback](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-select-in-fixed.png)

## Rollback

Se cambi idea, puoi eseguire il rollback di un’ottimizzazione implementata. Da **Suggerimenti risolti**, seleziona le righe da ripristinare, quindi fai clic su **Rollback**.

La finestra di dialogo **Rollback** elenca i suggerimenti di cui verrà eseguito il rollback, oltre ad avvisare che le ottimizzazioni implementate verranno rimosse dal percorso live per il traffico da IA agentica. Conferma, quindi fai clic su **Rollback** o **Annulla**.

![Finestra di dialogo Rollback che elenca i suggerimenti da ripristinare](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-rollback-dialog.png)

Al termine dell’operazione, verrà visualizzato il riepilogo **Rollback completato**. Chiudi il riepilogo per tornare alla dashboard.

![Rollback completato: rollback completati correttamente](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-rollback-confirm.png)

## Provalo nella demo

Esplora il flusso di lavoro Aggiungi riepiloghi delle trascrizioni multimediali nella [demo di Frescopa](https://play.bv.now/org/demo-org).
