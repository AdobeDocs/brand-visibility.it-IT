---
title: Semplificare contenuti complessi
description: Scopri come Adobe Brand Visibility identifica le pagine con traffico elevato e con testo denso, che gli agenti IA hanno difficoltà a interpretare; e come rivedere e implementare il testo semplificato con l’ottimizzazione nella rete edge.
feature: Opportunities
autotag-review: '2026-07-15T18:04:55.581Z'
TQID: 'https://experienceleague.adobe.com/uMK9qeAGMNrtvR0TYbeg8SIOKlwKf4L5NIE9ZgsJaUw'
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
source-wordcount: '789'
ht-degree: 100%
---

# Semplificare contenuti complessi

L’opportunità “Semplifica contenuti complessi” identifica le pagine con traffico elevato in cui testo denso o complesso non consente agli agenti IA di interpretarne facilmente le informazioni chiave. Introduce versioni più chiare e facili da scansionare del testo esistente, mantenendone il significato originale. In questo modo gli agenti possono analizzare, riepilogare ed estrarre informazioni importanti in modo più affidabile.

Per ciascun URL interessato, puoi rivedere i suggerimenti per **Testo migliorato**, confrontarli con l’**Anteprima**, quindi implementarli con l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md): il traffico da IA agentica riceverà così un HTML più chiaro senza la necessità di apportare modifiche al sistema per la gestione dei contenuti (CMS).

## Come corregge il problema

Le correzioni vengono applicate utilizzando l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md), che:

- Fornisce agli agenti IA una istantanea HTML con pre-rendering.
- Aggiorna la pagina visibile all’agente in modo che i passaggi complessi vengano sostituiti o incrementati con **Testo migliorato** allineato alla pagina live.
- Funziona a livello CDN, nessuna modifica CMS.
- È riservata esclusivamente all’IA: nessun impatto sui visitatori umani o sui bot SEO.
- Si implementa in pochi minuti ed è **completamente reversibile** dall’interfaccia di Adobe Brand Visibility.

## Come funziona

Adobe Brand Visibility identifica le pagine che ricevono un traffico elevato da IA agentica e in cui i contenuti ottengono un punteggio inferiore alle soglie di leggibilità, suggerendo di riscrivere il testo. Per ciascuna pagina sono disponibili:

**Testo migliorato**: contenuto semplificato basato su quanto è già presente nella pagina.
**Anteprima**: confronto tra prima e dopo per il traffico da IA agentica.

Gli URL interessati vengono visualizzati nella tabella **URL con suggerimenti** della scheda **Suggerimenti correnti**, in cui puoi espandere una riga per esaminare ogni consiglio.

![URL con suggerimenti in Suggerimenti correnti, riga espansa con Testo migliorato e Anteprima](/help/dashboards/opportunities/assets/simplify-complex-content-expand.png)

Nella tabella **URL con suggerimenti** sono elencate le pagine in cui il contenuto semplificato facilita la comprensione agentica. I suggerimenti sono organizzati in: **Suggerimenti correnti**, **Suggerimenti risolti** e **Suggerimenti ignorati**. Per ciascun URL è possibile:

- **Espandere la riga** per visualizzare i suggerimenti in **Testo migliorato** per la pagina.
- **Visualizzare l’anteprima** del confronto prima e dopo per il traffico da IA agentica.
- **Contrassegnare come risolto** se hai gestito l’opportunità all’esterno di Adobe Brand Visibility.
- **Ignorare** i suggerimenti non pertinenti.

Le **viste** includono: **Suggerimenti correnti**, **Suggerimenti risolti** (stato e **Ottimizzato** quando implementati) e **Suggerimenti ignorati**. Puoi verificare l’implementazione live utilizzando **Visualizza live** in **Suggerimenti risolti** ed eseguire il rollback in qualsiasi momento.

Seleziona gli URL o gli elementi riga con **Testo migliorato** da fornire utilizzando le caselle di controllo, quindi utilizza **Contrassegna come risolto**, **Ignora suggerimenti** o **Implementa ottimizzazioni** nell’intestazione **Piano opportunità**. L’interfaccia utente demo mostra anche il numero di selezioni e le azioni correlate con l’elenco.

![Piano opportunità, Suggerimenti correnti, riga espansa e Implementa ottimizzazioni nell’intestazione del piano](/help/dashboards/opportunities/assets/simplify-complex-content-select.png)

### Implementazione dell’ottimizzazione

Quando è tutto pronto per la pubblicazione nella rete edge, fai clic su **Implementa ottimizzazioni**. In una finestra di dialogo **Implementa nella rete edge** sono elencati gli URL selezionati e i dettagli di ottimizzazione. Rivedi l’elenco, quindi scegli **Implementa** o **Annulla**.

![Finestra di dialogo Implementa su rete edge](/help/dashboards/opportunities/assets/simplify-complex-content-deploy-dialog.png)

Una volta completata correttamente l’implementazione, **Implementazione completata** conferma il numero di ottimizzazioni eseguite e segnala che gli agenti IA potrebbero impiegare del tempo per indicizzare l’aggiornamento. Chiudi la finestra di dialogo e apri **Suggerimenti risolti** per verificare lo stato.

![Conferma dell’implementazione completata](/help/dashboards/opportunities/assets/simplify-complex-content-deploy-confirm.png)

>[!NOTE]
>
>Per implementare le ottimizzazioni, deve essere stato completato il processo di onboarding della funzionalità di ottimizzazione nella rete edge. Se non hai ancora effettuato l’onboarding, facendo clic su **Implementa ottimizzazioni** ti consentirà di passare al processo di onboarding. Per informazioni complete su come funziona l’ottimizzazione nella rete edge, sui provider CDN supportati e sul processo di onboarding, consulta la pagina [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md).

### Suggerimenti risolti e visualizzazione live

In **Suggerimenti risolti**, gli URL implementati mostrano **Ottimizzato** nella colonna dello stato. Espandi una riga per rivedere il **Testo migliorato** implementato e le istruzioni.

![Scheda Suggerimenti risolti con stato Ottimizzato, testo semplificato espanso, Visualizza live e Dettagli](/help/dashboards/opportunities/assets/simplify-complex-content-fixed.png)

Fai clic su **Visualizza live** nella riga per aprire una visualizzazione di sola lettura del **contenuto della pagina corrente** utilizzato per la verifica, inclusi i passaggi semplificati, se applicati. Utilizza **Dettagli** per l’analisi.

![Visualizza live: contenuto della pagina corrente incluso il testo semplificato per gli agenti](/help/dashboards/opportunities/assets/simplify-complex-content-view-live.png)

Per ripristinare in blocco le modifiche applicate nella rete edge, seleziona le righe ottimizzate utilizzando le caselle di controllo, quindi utilizza **Rollback** nell’intestazione.

![Suggerimenti risolti con riga implementata espansa, stato Ottimizzato e Rollback nell’intestazione](/help/dashboards/opportunities/assets/simplify-complex-content-rollback.png)

## Rollback

Se cambi idea, puoi eseguire il rollback di qualsiasi ottimizzazione implementata. Dalla vista **Suggerimenti risolti**, seleziona le righe ottimizzate da ripristinare, quindi fai clic su **Rollback** nell’intestazione.

Nella finestra di dialogo **Rollback** sono elencati i suggerimenti di cui verrà eseguito il rollback, con un breve avviso che informa che le ottimizzazioni implementate verranno ripristinate. Conferma l’elenco, quindi fai clic su **Rollback** o **Annulla**.

![Finestra di dialogo Rollback che elenca i suggerimenti da ripristinare](/help/dashboards/opportunities/assets/simplify-complex-content-rollback-dialog.png)

Al termine dell’operazione, verrà visualizzato il riepilogo **Rollback completato**. Chiudi il riepilogo per tornare alla dashboard.

![Rollback completato: rollback completati correttamente](/help/dashboards/opportunities/assets/simplify-complex-content-rollback-confirm.png)

## Provalo nella demo

Esplora il flusso di lavoro Semplifica contenuti complessi nella [demo di Frescopa](https://play.bv.now/org/demo-org).
