---
title: Aggiungere riepiloghi ottimizzati per LLM
description: Scopri come Adobe Brand Visibility identifica le pagine con traffico elevato prive di riepiloghi concisi e punti chiave per gli agenti IA, e come rivederle e implementarle con l’ottimizzazione nella rete edge.
feature: Opportunities
autotag-review: '2026-07-15T16:47:03.003Z'
TQID: 'https://experienceleague.adobe.com/InOzeT7WlDaACpB-WT0F-JqI1nopOJewihCP9eUQnNY'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '797'
ht-degree: 100%
---

# Aggiungere riepiloghi ottimizzati per LLM

L’opportunità Aggiungi riepiloghi ottimizzati per LLM identifica le pagine con traffico elevato ma prive di riepiloghi strutturati concisi, ossia quelle pagine in cui, per gli agenti IA, è più difficile comprendere rapidamente le informazioni. Introduce riepiloghi chiari e punti chiave sulla base dei contenuti della pagina. Questo consente agli agenti di interpretare e acquisire in modo più efficiente importanti affermazioni sul brand e aumenta la probabilità che il contenuto venga incluso in modo accurato nelle risposte IA.

Per ciascun URL interessato, puoi rivedere i suggerimenti generati dall’IA, quindi implementarli con l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md) in modo che il traffico da IA agentica riceva un contesto più chiaro e analizzabile senza la necessità di apportare modifiche nel sistema per la gestione dei contenuti (CMS).

## Come corregge il problema

Le correzioni vengono applicate utilizzando l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md), che:

- Fornisce agli agenti IA una istantanea HTML con pre-rendering.
- Arricchisce la pagina con riepiloghi e/o punti chiave nell’HTML che recupera.
- Funziona a livello CDN, nessuna modifica CMS.
- È destinata esclusivamente all’IA: nessun impatto sui visitatori umani o sui bot SEO.
- Si implementa in pochi minuti ed è **completamente reversibile** dall’interfaccia di Adobe Brand Visibility.

## Come funziona

Adobe Brand Visibility identifica le pagine con traffico elevato in cui i **riepiloghi** e i **punti chiave** a livello di pagina o di sezione aiuterebbero la comprensione da parte dell’IA. Gli URL interessati vengono visualizzati nella tabella **URL con suggerimenti** della scheda **Suggerimenti correnti**, in cui puoi espandere una riga per esaminare ogni consiglio.

![URL con suggerimenti correnti in Suggerimenti correnti, riga espansa con suggerimenti di riepilogo a livello di pagine e sezioni](/help/dashboards/opportunities/assets/add-llm-friendly-summaries-expand.png)

Nella tabella **URL con suggerimenti** sono elencate le pagine in cui i riepiloghi potrebbero facilitare l’individuazione agentica. I suggerimenti sono organizzati in **Suggerimenti correnti**, **Suggerimenti risolti** e **Suggerimenti ignorati**. Per ciascun URL è possibile:

- **Espandere la riga** per visualizzare l’analisi e il testo di riepilogo proposto (e i punti chiave se inclusi).
- **Visualizzare l’anteprima** del confronto prima e dopo per il traffico da IA agentica.
- **Contrassegnare come risolto** se hai gestito l’opportunità all’esterno di Adobe Brand Visibility.
- **Ignorare** i suggerimenti non pertinenti.

Ogni voce espansa mostra istruzioni di riepilogo a livello di pagina e di sezione, il testo **generato dall’IA**, controlli di modifica e contesto associato alla pagina live.

Fai clic su **Anteprima** nella colonna **Azioni** per aprire l’anteprima dell’ottimizzazione. Viene confrontato l’aspetto attuale della pagina per il traffico da IA agentica con la vista post-ottimizzazione, ad esempio, il contenuto di **riepilogo** e **punto chiave** è inserito e allineato ai posizionamenti suggeriti. Puoi aprire o chiudere l’anteprima in qualsiasi momento prima dell’implementazione.

Quando tutto è pronto per la pubblicazione, seleziona gli elementi del riepilogo e dei punti chiave utilizzando le caselle di controllo. Il piè di pagina mostra il numero di elementi selezionati e fornisce **Contrassegna come risolto**, **Ignora suggerimenti** e **Implementa ottimizzazioni**.

![Suggerimenti correnti con elementi della riga di riepilogo selezionati e Implementa ottimizzazioni nel piè di pagina](/help/dashboards/opportunities/assets/add-llm-friendly-summaries-select-url.png)

### Implementazione dell’ottimizzazione

Quando è tutto pronto per la pubblicazione nella rete edge, fai clic su **Implementa ottimizzazioni**. In una finestra di dialogo **Implementa nella rete edge** sono elencati gli URL selezionati e i dettagli di ottimizzazione. Rivedi l’elenco, quindi scegli **Implementa** o **Annulla**.

![Finestra di dialogo Implementa su rete edge](/help/dashboards/opportunities/assets/add-llm-friendly-summaries-deploy-dialog.png)

Una volta completata correttamente l’implementazione, **Implementazione completata** conferma il numero di ottimizzazioni eseguite e segnala che gli agenti IA potrebbero impiegare del tempo per indicizzare l’aggiornamento. Chiudi la finestra di dialogo e apri **Suggerimenti risolti** per verificare lo stato.

![Conferma dell’implementazione completata](/help/dashboards/opportunities/assets/add-llm-friendly-summaries-deploy-confirm.png)

>[!NOTE]
>
>Per implementare le ottimizzazioni, deve essere stato completato il processo di onboarding della funzionalità di ottimizzazione nella rete edge. Se non hai ancora effettuato l’onboarding, facendo clic su **Implementa ottimizzazioni** ti consentirà di passare al processo di onboarding. Per informazioni complete su come funziona l’ottimizzazione nella rete edge, sui provider CDN supportati e sul processo di onboarding, consulta la pagina [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md).

### Suggerimenti risolti e visualizzazione live

In **Suggerimenti risolti**, gli URL implementati mostrano **Ottimizzato** nella colonna dello stato. Espandi una riga per rivedere il testo del riepilogo implementato e le istruzioni.

![Scheda Suggerimenti risolti con stato Ottimizzato, riepiloghi implementati espansi, Visualizza live e Dettagli](/help/dashboards/opportunities/assets/add-llm-friendly-summaries-fixed.png)

Fai clic su **Visualizza live** nella riga per aprire una visualizzazione di sola lettura del **contenuto della pagina corrente** utilizzato per la verifica, inclusi i blocchi **riepilogo** e **punti chiave** inseriti, se applicati. Utilizza **Dettagli** per l’analisi. Per ripristinare in blocco le modifiche apportare nella rete edge, seleziona le righe ottimizzate utilizzando le caselle di controllo, quindi utilizza **Rollback** nell’intestazione.

![Suggerimenti risolti con caselle di controllo per la selezione in blocco prima del rollback](/help/dashboards/opportunities/assets/add-llm-friendly-summaries-select-in-fixed.png)

## Rollback

Se cambi idea, puoi eseguire il rollback di qualsiasi ottimizzazione implementata. Dalla vista **Suggerimenti risolti**, seleziona le righe ottimizzate da ripristinare, quindi fai clic su **Rollback** nell’intestazione.

Nella finestra di dialogo **Rollback** sono elencati i suggerimenti di cui verrà eseguito il rollback, con un breve avviso che informa che le ottimizzazioni implementate verranno ripristinate. Conferma l’elenco, quindi fai clic su **Rollback** o **Annulla**.

![Finestra di dialogo Rollback che elenca i suggerimenti da ripristinare](/help/dashboards/opportunities/assets/add-llm-friendly-summaries-rollback-dialog.png)

Al termine dell’operazione, verrà visualizzato il riepilogo **Rollback completato**. Chiudi il riepilogo per tornare alla dashboard.

![Rollback completato: rollback completati correttamente](/help/dashboards/opportunities/assets/add-llm-friendly-summaries-rollback-confirm.png)

## Provalo nella demo

Esplora il flusso di lavoro Aggiungi riepiloghi ottimizzati per LLM nella [demo di Frescopa](https://play.bv.now/org/demo-org).
