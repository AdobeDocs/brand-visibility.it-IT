---
title: Aggiungi domande frequenti pertinenti
description: Scopri come Adobe Brand Visibility identifica le pagine con traffico elevato ma prive di contenuti strutturati di tipo Domande e risposte per gli agenti IA, e come rivedere e implementare le domande frequenti generate dall’IA con l’ottimizzazione nella rete edge.
feature: Opportunities
autotag-review: '2026-07-15T16:47:24.291Z'
TQID: 'https://experienceleague.adobe.com/ObmJKEvR9-ovzugCtAsRkcUBemcsMw6cNwizkuKYPcc'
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
source-wordcount: '746'
ht-degree: 100%
---

# Aggiungi domande frequenti pertinenti

L’opportunità Aggiungi domande frequenti pertinenti identifica pagine con traffico elevato ma prive di contenuti strutturati di tipo Domande e risposte, spesso utilizzati dagli agenti IA per generare le risposte. Introduce contenuti pertinenti per **domande frequenti allineate all’intento**, in base al materiale già presente nella pagina. Questo consente agli agenti di abbinare in modo più diretto le domande degli utenti ai tuoi contenuti.

Per ciascun URL interessato, puoi rivedere i suggerimenti per domande frequenti generati dall’IA, quindi implementarli con l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md) in modo che il traffico da IA agentica riceva un contesto di domande e risposte più chiaro, senza la necessità di apportare modifiche nel sistema per la gestione dei contenuti (CMS).

## Come corregge il problema

Le correzioni vengono applicate utilizzando l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md), che:

- Fornisce agli agenti IA una istantanea HTML con pre-rendering.
- Arricchisce la pagina con il contenuto delle domande frequenti nell’HTML che recupera.
- Funziona a livello CDN, nessuna modifica CMS.
- È riservata esclusivamente all’IA: nessun impatto sui visitatori umani o sui bot SEO.
- Si implementa in pochi minuti ed è **completamente reversibile** dall’interfaccia di Adobe Brand Visibility.

## Come funziona

Adobe Brand Visibility identifica le pagine con traffico elevato in cui i contenuti delle Domande e risposte sono assenti o scarsi, in base al set di prompt del tuo brand. Gli URL interessati vengono visualizzati nella tabella **URL con suggerimenti** della scheda **Suggerimenti correnti**, in cui puoi espandere una riga per esaminare ciascun consiglio.

![URL con suggerimenti in Suggerimenti correnti, riga espansa con prompt con domande frequenti e risposte generate dall’IA](/help/dashboards/opportunities/assets/add-relevant-faqs-expand.png)

Nella tabella **URL con suggerimenti** sono elencate le pagine in cui le domande frequenti facilitano l’individuazione basata su IA. I suggerimenti sono organizzati in: **Suggerimenti correnti**, **Suggerimenti risolti** e **Suggerimenti ignorati**. Per ciascun URL è possibile:

- **Espandere la riga** per visualizzare il contenuto delle domande frequenti proposte per la pagina.
- **Visualizzare l’anteprima** del confronto prima e dopo per il traffico da IA agentica.
- **Contrassegnare come risolto** se hai gestito l’opportunità all’esterno di Adobe Brand Visibility.
- **Ignorare** i suggerimenti non pertinenti.

Ciascuna voce espansa elenca i **prompt** delle domande frequenti, le risposte suggerite **generate dall’IA**, brevi **ragionamenti** e le **origini** associate alla pagina. La tabella mostra anche quante domande frequenti vengono suggerite per URL e il **Traffico da IA agentica (4 settimane)** per aiutarti a definire le priorità.

Fai clic su **Anteprima** su una riga per aprire l’anteprima dell’ottimizzazione. Viene confrontato l’aspetto attuale della pagina per il traffico da IA agentica con la vista post-ottimizzazione, ad esempio, il nuovo blocco **Domande frequenti**.

![Anteprima delle ottimizzazioni confrontando la visualizzazione dell’agente corrente con quella dell’agente di post-ottimizzazione con le domande frequenti](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-01.png)

Seleziona i suggerimenti per le domande frequenti da fornire utilizzando le caselle di controllo delle righe. Il piè di pagina mostra il numero di elementi selezionati e fornisce le opzioni **Contrassegna come risolto**, **Ignora suggerimenti** e **Implementa ottimizzazioni**.

![Suggerimenti per le domande frequenti selezionate in Suggerimenti correnti con implementazione delle ottimizzazioni](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-02.png)

### Implementazione dell’ottimizzazione

Quando è tutto pronto per la pubblicazione nella rete edge, fai clic su **Implementa ottimizzazioni**. Nella finestra di dialogo **Implementa nella rete edge** sono elencati gli URL, le domande e le risposte che stai per inviare. Rivedi l’elenco, quindi scegli **Implementa** o **Annulla**.

![Finestra di dialogo Implementa su rete edge](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-03.png)

Una volta completata correttamente l’implementazione, **Implementazione completata** conferma il numero di ottimizzazioni eseguite. Chiudi la finestra di dialogo e apri **Suggerimenti risolti** per verificare lo stato.

![Conferma dell’implementazione completata](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-04.png)

>[!NOTE]
>
>Per implementare le ottimizzazioni, deve essere stato completato il processo di onboarding della funzionalità di ottimizzazione nella rete edge. Se non hai ancora effettuato l’onboarding, facendo clic su **Implementa ottimizzazioni** ti consentirà di passare al processo di onboarding. Per informazioni complete su come funziona l’ottimizzazione nella rete edge, sui provider CDN supportati e sul processo di onboarding, consulta la pagina [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md).

### Suggerimenti risolti e visualizzazione live

In **Suggerimenti risolti**, gli URL implementati mostrano **Ottimizzato** nella colonna dello stato. Espandi una riga per rivedere il contenuto delle domande frequenti live, utilizza **Dettagli** per l’analisi oppure fai clic su **Visualizza live** per aprire una visualizzazione di sola lettura del **contenuto della pagina corrente** da utilizzare per la verifica, inclusa la sezione **Domande frequenti** inserita.

![Suggerimenti risolti con stato Ottimizzato, Visualizza live e Rollback](/help/dashboards/opportunities/assets/add-relevant-faqs-fixed.png)

La finestra **Visualizza Live** mostra la struttura della pagina e il testo delle domande frequenti così come visualizzate nella verifica.

![Visualizza live: contenuto pagina corrente incluse le domande frequenti](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-05.png)

## Rollback

Se cambi idea, puoi eseguire il rollback di qualsiasi ottimizzazione implementata. Dalla vista **Suggerimenti risolti**, puoi selezionare le righe ottimizzate da ripristinare, quindi fai clic su **Rollback** nell’intestazione.

Nella finestra di dialogo **Rollback** sono elencati i suggerimenti di cui verrà eseguito il rollback, con un breve avviso che informa che le ottimizzazioni implementate verranno ripristinate. Conferma l’elenco, quindi fai clic su **Rollback** o **Annulla**.

![Finestra di dialogo Rollback che elenca i suggerimenti da ripristinare](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-07.png)

Al termine dell’operazione, verrà visualizzato il riepilogo **Rollback completato**. Chiudi il riepilogo per tornare alla dashboard.

![Rollback completato: rollback completati correttamente](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-08.png)

## Provalo nella demo

Esplora il flusso di lavoro Aggiungi domande frequenti pertinenti nella [demo di Frescopa](https://play.bv.now/org/demo-org).
