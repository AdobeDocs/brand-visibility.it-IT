---
title: Aggiungi sommario
description: Scopri come Adobe Brand Visibility identifica le pagine a traffico elevato prive di una chiara struttura di navigazione per gli agenti IA e come rivedere e implementare un sommario tramite l’ottimizzazione nella rete edge.
feature: Opportunities
autotag-review: '2026-07-15T16:47:42.882Z'
TQID: 'https://experienceleague.adobe.com/x-7FiZKCLMmEfm1x2lQNtfOd4su1MyGLrcAtLnjpaqw'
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
source-wordcount: '626'
ht-degree: 100%
---

# Aggiungi sommario

L’opportunità Aggiungi sommario identifica le pagine a traffico elevato ma prive di un **sommario** chiaro e di una guida strutturale, ossia quelle che gli agenti IA hanno più difficoltà ad analizzare per associare le domande degli utenti alle sezioni giuste. Introduce un sommario strutturato con **intestazioni collegate tramite ancoraggio** che riflettono le sezioni principali della pagina. Questa struttura aiuta gli agenti a estrarre, mappare e citare in modo più affidabile i passaggi rilevanti.

Per ciascun URL interessato, puoi rivedere le voci del sommario suggerite, quindi implementarle tramite l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md) in modo che il traffico da IA agentica riceva un contesto di navigazione più chiaro, senza che sia necessario apportare modifiche nel sistema per la gestione dei contenuti (CMS).

## Come corregge il problema

Le correzioni vengono applicate utilizzando l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md), che:

- Fornisce agli agenti IA una istantanea HTML con pre-rendering.
- Aggiunge un sommario alla pagina.
- Funziona a livello CDN, nessuna modifica CMS.
- È riservata esclusivamente all’IA: nessun impatto sui visitatori umani o sui bot SEO.
- Si implementa in pochi minuti ed è **completamente reversibile** dall’interfaccia di Adobe Brand Visibility.

## Come funziona

Adobe Brand Visibility identifica le pagine con traffico elevato in cui un **Sommario** può migliorare il modo in cui gli agenti IA riconoscono titoli e sezioni. Per ciascuna pagina, i suggerimenti si basano su intestazioni già presenti in essa, in modo che il sommario ne rifletta la struttura.

Gli URL interessati vengono visualizzati nella tabella **URL con suggerimenti** della scheda **Suggerimenti correnti**.

In **Suggerimenti correnti**, per ogni URL puoi:

- **Espandere la riga** per esaminare il sommario proposto (analizzato a partire dai titoli presenti sulla pagina e presentato come voci collegate tramite ancoraggio).
- **Visualizzare l’anteprima** tramite un confronto tra il prima e il dopo.
- **Contrassegnare come risolto** se hai gestito l’opportunità all’esterno di Adobe Brand Visibility.
- **Ignorare** i suggerimenti non pertinenti.

I suggerimenti sono organizzati in **Suggerimenti correnti**, **Suggerimenti risolti** e **Suggerimenti ignorati**, coerenti con le altre opportunità di ottimizzazione nella rete edge.

### Implementazione dell’ottimizzazione

Quando è tutto pronto per la pubblicazione nella rete edge, seleziona i suggerimenti del sommario che desideri implementare. Il piè di pagina riepiloga il numero di elementi selezionati e in genere offre **Contrassegna come risolto**, **Ignora suggerimenti** e **Implementa ottimizzazioni**.

Fai clic su **Implementa ottimizzazioni**. Nella finestra di dialogo **Implementa nella rete edge** sono elencati gli URL selezionati e i dettagli di ottimizzazione. Rivedi l’elenco, quindi scegli **Distribuisci** o **Annulla**.

Dopo il completamento dell’implementazione, **Implementazione completata** conferma il numero di ottimizzazioni pubblicate. Chiudi la finestra di dialogo e apri **Suggerimenti risolti** per verificare lo stato.

>[!NOTE]
>
>Per implementare le ottimizzazioni, deve essere stato completato il processo di onboarding della funzionalità di ottimizzazione nella rete edge. Se non hai ancora effettuato l’onboarding, facendo clic su **Implementa ottimizzazioni** ti consentirà di passare al processo di onboarding. Per informazioni complete su come funziona l’ottimizzazione nella rete edge, sui provider CDN supportati e sul processo di onboarding, consulta la pagina [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md).

### Suggerimenti risolti e visualizzazione live

In **Suggerimenti risolti**, gli URL implementati mostrano **Ottimizzato** nella colonna dello stato. Espandi una riga per rivedere il sommario implementato, utilizza **Dettagli** per le analisi, se disponibili, oppure fai clic su **Visualizza live** per aprire una vista in sola lettura del **contenuto corrente della pagina**, così come viene visualizzato, per la verifica (incluso il **Sommario** inserito).

Per ripristinare le modifiche edge in blocco, seleziona le righe ottimizzate utilizzando le caselle di controllo, quindi utilizza **Rollback** nell’intestazione.

## Rollback

Se cambi idea, puoi eseguire il rollback di un’ottimizzazione implementata. Dalla vista **Suggerimenti risolti**, seleziona le righe ottimizzate che desideri ripristinare, quindi fai clic su **Rollback** nell’intestazione.

Nella finestra di dialogo **Rollback** sono elencati i suggerimenti di cui verrà eseguito il rollback, con un breve avviso che informa che le ottimizzazioni implementate verranno ripristinate. Conferma l’elenco, quindi fai clic su **Rollback** o **Annulla**.

Al termine dell’operazione verrà visualizzato un riepilogo che indica **Rollback completato**; chiudilo per tornare alla dashboard.
