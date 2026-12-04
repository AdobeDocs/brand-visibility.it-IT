---
title: Recupera visibilità dei contenuti
description: Scopri come Adobe Brand Visibility identifica le pagine in cui i contenuti importanti sono nascosti agli agenti IA e come recuperarne la visibilità utilizzando l’ottimizzazione basata su rete edge.
feature: Opportunities
nudge: edit
autotag-review: '2026-07-15T18:06:12.342Z'
TQID: 'https://experienceleague.adobe.com/ILtulZHGNjX0Qes77aNZMe-Fs66BLryK3kHcORZ58A8'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 48f036b083651e9e05d7f931106306a7e50a42e0
workflow-type: tm+mt
source-wordcount: '971'
ht-degree: 95%
---

# Recupera visibilità dei contenuti

Gli agenti IA possono citare solo i contenuti a cui hanno accesso. Se alcuni contenuti chiave delle tue pagine sono nascosti dietro il rendering lato client e il caricamento dinamico (come descrizioni di prodotti, valutazioni degli utenti, ricette e commenti), tali contenuti non possono essere rilevati dagli agenti IA. Contenuti preziosi diventano quindi invisibili a quei sistemi che dovrebbero invece essere in grado di citarli nelle loro risposte.

L’opportunità Recupera visibilità dei contenuti identifica le pagine del tuo sito che presentano questa lacuna di visibilità. Per ogni pagina identificata, vengono mostrati esattamente i contenuti invisibili all’agente IA, evidenzia il divario di visibilità e ti consente di applicare direttamente le correzioni senza apportare variazioni al CMS o coinvolgere gli sviluppatori.

Mette subito in evidenza tre metriche chiave:

- **Gli URL**: numero di pagine identificate con un divario di visibilità dei contenuti.
- **Il guadagno di contenuti stimato**: il moltiplicatore stimato di contenuti che potrebbero essere recuperati applicando l’ottimizzazione.
- **La visibilità media dei contenuti**: la percentuale media di contenuti attualmente visibili agli agenti IA nelle pagine interessate.

![Dashboard Recupera visibilità dei contenuti](/help/dashboards/opportunities/assets/recover-content-visibility-overview.png)

Per una panoramica video di questa opportunità, puoi guardare [Recupera visibilità dei contenuti](https://experienceleague.adobe.com/it/docs/brand-visibility-learn/tutorials/technical/what-is-optimize-at-the-edge).

Questa opportunità può essere ottimizzata mediante l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md). Le ottimizzazioni sono fornite esclusivamente agli agenti IA, senza alcun impatto sui visitatori umani (consegna solo a bot). Le ottimizzazioni sono quindi applicate a livello CDN senza dover apportare variazioni al CMS e possono avere effetto in pochi minuti senza coinvolgere gli sviluppatori, garantendo un’implementazione rapida e a basso rischio.

## Come funziona

Adobe Brand Visibility analizza le tue pagine confrontando ciò a cui gli agenti IA possono accedere con ciò che è effettivamente presente sulla pagina. Le pagine che ricevono un traffico da IA agentica elevato ma presentano una bassa visibilità dei contenuti vengono mostrate nella tabella **URL con suggerimenti**, ordinate per priorità in base al volume di traffico da IA agentica.

Per ciascun URL interessato, Adobe Brand Visibility fornisce:

- **L’analisi IA**: descrizione del contenuto mancante e del motivo della sua rilevanza per la citabilità negli LLM, insieme a un elenco di riferimenti al contenuto che potrebbero essere recuperati
- **La visibilità dei contenuti**: percentuale di contenuti attualmente visibili agli agenti IA in quella pagina
- **Il rapporto di guadagno dei contenuti**: moltiplicatore stimato dei contenuti recuperabili se viene applicata l’ottimizzazione
- **L’anteprima**: confronto di HTML affiancati che mostra l’aspetto attuale della pagina rispetto a quello successivo all’ottimizzazione, affinché tu possa convalidare la modifica prima dell’implementazione

La correzione viene applicata utilizzando l’[ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md), la funzionalità di implementazione basata su rete edge di Adobe che offre agli user agent di LLM un’istantanea HTML con pre-rendering completo e ottimizzata per l’IA a livello CDN, recuperando contenuti precedentemente nascosti senza intervenire sul CMS.

<!-- [URLs with suggestions](/help/dashboards/opportunities/assets/recover-content-visibility-urls.png)-->

## URL con suggerimenti

La tabella degli **URL con suggerimenti** elenca tutte le pagine interessate e può essere filtrata per classificazione. Per ciascun URL è possibile:

- **Espandere la riga** per visualizzare l’analisi IA, inclusi i contenuti mancanti e il motivo della rilevanza.
- **Mostrare l’anteprima** del confronto di HTML affiancati tra la pagina corrente e la versione successiva all’ottimizzazione.
- **Contrassegnarlo come corretto** dopo aver risolto il problema.
- **Ignorare** i suggerimenti non pertinenti.

I suggerimenti sono organizzati in tre viste: **Suggerimenti correnti**, **Suggerimenti risolti** e **Suggerimenti ignorati**. Una volta implementato, un suggerimento passa in Suggerimenti risolti con stato **Ottimizzato** e un’azione **Visualizza live** per verificare che l’ottimizzazione sia attiva per il traffico da IA agentica. È inoltre possibile ripristinare la versione precedente dei suggerimenti risolti in qualsiasi momento.

![Suggerimenti risolti con stato Ottimizzato](/help/dashboards/opportunities/assets/recover-content-visibility-fixed.png)

## Implementazione dell’ottimizzazione

Dopo aver rivisto i suggerimenti e selezionato gli URL da ottimizzare, fai clic su **Implementa ottimizzazioni** per pubblicare la correzione al livello edge della rete CDN. La finestra di dialogo di conferma **Implementa su rete edge** mostra gli URL selezionati, il loro tipo (Pre-rendering) e il suggerimento applicato. Dopo l’implementazione, una schermata conferma gli URL ottimizzati correttamente.

>[!NOTE]
>
>Per implementare le ottimizzazioni, deve essere stato completato il processo di onboarding della funzionalità di ottimizzazione nella rete edge. Se non hai ancora effettuato l’onboarding, facendo clic su **Implementa ottimizzazioni** ti consentirà di passare al processo di onboarding. Per informazioni complete su come funziona l’ottimizzazione nella rete edge, sui provider CDN supportati e sul processo di onboarding, consulta la pagina [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md).

![Finestra di dialogo Implementa nella rete edge](/help/dashboards/opportunities/assets/recover-content-visibility-deploy.png)

## Ripristino di visibilità dei contenuti: scelta delle pagine corrette

Questo video spiega perché Recover Visibility richiede un volume (oltre 20 URL) per funzionare e come configurarlo correttamente.

>[!VIDEO](https://video.tv.adobe.com/v/3509018/?captions=ita&learn=on){transcript=true}

## Provalo nella demo

Guarda in azione l’opportunità Recupera visibilità dei contenuti utilizzando l’ambiente demo di Frescopa.

[Visualizza Recupera visibilità dei contenuti nella demo di Frescopa](https://play.bv.now/org/demo-org/opportunities/prerender/75729489-756a-4c2b-9905-155b1715da5c)

## Domande frequenti

**Perché il contenuto della mia pagina è nascosto agli agenti IA?**

La maggior parte dei siti web moderni si basa su JavaScript per caricare contenuti in modo dinamico dopo la richiesta della pagina iniziale. Gli agenti IA generalmente non eseguono JavaScript, pertanto i contenuti sottoposti a rendering lato client (inserzioni di prodotti, recensioni degli utenti, collegamenti agli articoli di blog ed elementi simili) non sono mai visualizzati dall’agente IA, anche se è del tutto visibile ai visitatori umani.

**Questa ottimizzazione interessa i visitatori umani o i bot della SEO?**

No. L’ottimizzazione nella rete edge è rivolta solo agli agenti utente IA. I visitatori umani e i bot della SEO ricevono la pagina originale esattamente come prima, senza variazioni della loro esperienza o delle loro prestazioni.

**Devo cambiare il mio CMS o coinvolgere sviluppatori?**

No. L’ottimizzazione viene applicata al livello edge della rete CDN e non richiede modifiche di authoring, implementazioni del codice né il coinvolgimento di sviluppatori. Una volta effettuato l’onboarding per l’ottimizzazione nella rete edge, puoi implementare e ripristinare la versione precedente delle modifiche in pochi minuti direttamente dall’interfaccia di Adobe Brand Visibility.

**Cosa succede se il contenuto della mia pagina cambia dopo la distribuzione?**

Per l’opportunità Recupera visibilità dei contenuti, Adobe Brand Visibility utilizza impostazioni TTL di cache ridotta, in modo che qualsiasi aggiornamento dei contenuti sul sito possa attivare un aggiornamento in pochi minuti. Gli agenti IA riceveranno sempre la versione più aggiornata del contenuto.

**Come posso iniziare a usare l’ottimizzazione nella rete edge?**

Consulta la pagina [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md) per il processo di onboarding completo, le guide alla configurazione CDN e i prerequisiti.
