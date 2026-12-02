---
title: Arricchimento del catalogo prodotti
description: Scopri in che modo Adobe Brand Visibility identifica i prodotti con descrizioni generiche o tecnicamente complesse e come migliorarle mediante arricchimenti narrativi generati dall’IA, con tecnologia Adobe Commerce.
feature: Opportunities
autotag-review: '2026-07-15T17:49:49.047Z'
TQID: 'https://experienceleague.adobe.com/icskl9CwYYRbnFNXWLflduAD9Eba1y4xtXTKaebh-hs'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: a6256a78-8814-462c-9627-86699b39cee1
    internal-label: Commerce
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 4919b6b556b3357a054ae01a3f7c15cfa6821afc
workflow-type: tm+mt
source-wordcount: '1288'
ht-degree: 96%
---

# Arricchire il catalogo prodotti

Gli LLM tentano di collegare gli attributi dei prodotti al loro valore reale, a casi d’uso e all’intento dell’acquirente. Quando i nomi e le descrizioni dei prodotti non ne comunicano chiaramente il valore, è meno probabile che i prodotti vengano citati, consigliati o visualizzati nelle ricerche basate sull’IA. Gli agenti IA, infatti, ragionano attraverso relazioni, e non attraverso campi di dati non elaborati. Un elenco di prodotti con un nome come “Macinacaffè X200” e una descrizione che elenca le specifiche tecniche (potenza del motore, impostazioni di macinazione, ecc.) fornisce a un LLM pochi elementi da poter utilizzare quando un acquirente chiede “il miglior macinacaffè per espresso per un barista domestico”.

L’opportunità di arricchimento del catalogo prodotti identifica i prodotti del tuo catalogo Commerce in cui nomi e descrizioni risultano troppo generici, tecnicamente complessi o troppo ambigui per consentire un’interpretazione accurata da parte degli LLM. Grazie alla tecnologia Adobe Commerce, genera arricchimenti basati su narrazioni e ricchi di informazioni sull’intento per i nomi e le descrizioni dei prodotti e li applica direttamente al catalogo Commerce con un solo clic.

Mette subito in evidenza due metriche chiave:

- **URL**: un elenco di pagine di dettagli prodotto (prodotti del catalogo) valutate per la qualità dell’arricchimento.
- **Traffico da IA agentica**: il totale delle visite e delle interazioni in un sito avviate e guidate da agenti IA autonomi (come assistenti o bot basati su LLM) che agiscono per conto degli utenti per scoprire, recuperare o interagire con i contenuti.

![Dashboard Arricchisci il catalogo prodotti](/help/dashboards/opportunities/assets/enrich-product-catalog-overview.png)

## Come funziona

Adobe Commerce Catalog Agent legge i dati del catalogo prodotti e analizza ciascun SKU di prodotto, inclusi tutti gli attributi tecnici, il contesto della categoria, le varianti e il nome e la descrizione esistenti. Identifica i prodotti il cui nome o la descrizione corrente non riescono a comunicare il valore rilevante per l’acquirente e genera un’alternativa arricchita che traduce i dettagli tecnici in un linguaggio chiaro e allineato all’intento.

Ad esempio, un prodotto denominato *“Macinacaffè X200”* con una descrizione che elenca “18 impostazioni di macinazione, motore 450W” potrebbe essere arricchito per spiegare che “X200 garantisce un espresso dalla consistenza pari a quella dei bar, perché il suo sistema di macinazione a 18 fasi si combina a un motore ad alta coppia per risultati ripetibili a casa”. Attributi come prezzo e inventario sono intenzionalmente esclusi dall’arricchimento: Catalog Agent si concentra sugli attributi che stimolano il valore e spiegano cos’è il prodotto, come viene utilizzato e perché è importante per un acquirente.

I prodotti con suggerimenti di arricchimento vengono visualizzati nella tabella **URL con suggerimenti**, con priorità in base all’impatto dell’arricchimento. Per ciascun prodotto identificato, Adobe Brand Visibility fornisce:

- **Nome corrente**: il nome del prodotto esistente visualizzato nel catalogo Adobe Commerce.
- **Nome aggiornato**: il nome di prodotto generato dall’IA, basato sul valore, che comunica il contesto rilevante per l’acquirente e il relativo intento agli LLM.
- **Descrizione corrente**: la descrizione del prodotto esistente visualizzata nel catalogo Adobe Commerce.
- **Descrizione suggerita**: la descrizione generata dall’IA che traduce gli attributi tecnici del prodotto in una narrazione che consente agli LLM di comprendere cos’è il prodotto, il suo valore narrativo e perché è importante.

![Tabella dei prodotti con suggerimenti](/help/dashboards/opportunities/assets/enrich-product-catalog-suggestions.png)

## Prodotti con suggerimenti

Nella tabella **URL con suggerimenti** sono elencati tutti i prodotti con opportunità di arricchimento. Per ciascun prodotto puoi:

- **Espandere la riga** per visualizzare l’analisi IA e l’arricchimento proposto.
- **Modificare** il nome o la descrizione del prodotto proposti prima di applicarli, per allinearli alle linee guida del merchandising e alla voce del tuo brand.
- **Implementare l’ottimizzazione** per i prodotti che desideri arricchire e pubblicarla direttamente nel tuo catalogo Adobe Commerce.
- **Contrassegnarlo come risolto** una volta che l’arricchimento è stato rivisto e applicato.
- **Ignorare** i suggerimenti non rilevanti per la strategia del catalogo.

I suggerimenti sono organizzati in tre viste: **Suggerimenti correnti**, **Suggerimenti risolti** e **Suggerimenti ignorati**. Dopo aver applicato un arricchimento, questo viene spostato in Suggerimenti risolti con lo stato **Applicato** e un’azione **Visualizza nel catalogo** per verificare l’aggiornamento in Adobe Commerce. Gli arricchimenti applicati possono essere ripristinati in qualsiasi momento, recuperando il nome e la descrizione del prodotto originali.

<!--[Fixed suggestions with Applied status](/help/dashboards/opportunities/assets/enrich-product-catalog-fixed.png)-->

## Implementazione dell’ottimizzazione

Dopo aver rivisto e modificato facoltativamente i suggerimenti per i prodotti selezionati, fai clic su **Implementa ottimizzazioni** per pubblicare il nome e la descrizione del prodotto aggiornati nel catalogo Adobe Commerce. Una finestra di dialogo di conferma mostra i prodotti selezionati e le modifiche applicate. Dopo la conferma, una schermata dei risultati conferma quali prodotti sono stati aggiornati correttamente.

Poiché gli arricchimenti vengono applicati direttamente al catalogo di Adobe Commerce, i nomi e le descrizioni dei prodotti aggiornati sono immediatamente disponibili su tutti i canali che utilizzano il catalogo, inclusi i le vetrine, i feed pubblicitari e tutte le integrazioni di prodotti LLM dirette. In questo modo, ogni superficie in cui appare il prodotto comunica informazioni coerenti e di alta qualità. Per ulteriori informazioni sull&#39;arricchimento del catalogo in Commerce Admin, consulta la [documentazione di Adobe Commerce](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/enrich-products/enrich-product-catalog).

>[!NOTE]
>
>L’arricchimento del catalogo richiede che Adobe Brand Visibility sia collegato ad Adobe Commerce. Se l’istanza Commerce non è ancora collegata ad Adobe Brand Visibility, il sistema ti reindirizzerà alla configurazione della connessione prima di poter applicare gli arricchimenti. [Ulteriori informazioni](../adobe-commerce-integration.md) su come connettere Adobe Commerce su Cloud o Adobe Commerce Optimizer a Adobe Brand Visibility.

![Finestra di dialogo Applica arricchimenti](/help/dashboards/opportunities/assets/enrich-product-catalog-deploy.png)

## Provalo nella demo

Scopri come funziona l’opportunità di arricchimento del catalogo prodotti utilizzando l’ambiente demo di Frescopa.

[Vedi Product Catalog enrichment (Arricchire il catalogo prodotti) nella demo Frescopa](https://play.bv.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)

## Domande frequenti

**Perché i nomi e le descrizioni dei prodotti generici impediscono la reperibilità IA?**

Gli LLM non confrontano i prodotti con le query dell’acquirente cercando la sovrapposizione delle parole chiave. Ragionano sulle relazioni, per collegare ciò che un acquirente intende trovare con ciò che un prodotto effettivamente fa, a chi è destinato e come si confronta con le alternative. Un nome o una descrizione di prodotto che elenca le specifiche tecniche senza comunicare valore reale offre a un LLM un contesto molto limitato. Di conseguenza, è meno probabile che il tuo prodotto venga citato quando un acquirente pone una domanda pertinente, anche se il tuo prodotto è la migliore corrispondenza per le sue esigenze.

**Quali attributi di prodotto utilizza Catalog Agent per generare arricchimenti?**

Catalog Agent utilizza attributi che generano valore nel catalogo Commerce per aiutare gli LLM a comprendere cos’è un prodotto, come viene utilizzato e perché è importante. Attributi che generano valore, come le caratteristiche del prodotto, i casi d’uso, le proprietà del materiale, il contesto della categoria e i dettagli di compatibilità. Attributi come prezzo e livelli di inventario sono intenzionalmente esclusi, in quanto non contribuiscono alla comprensione semantica dei prodotti e possono rendere le descrizioni meno affidabili con il variare delle condizioni.

**Posso modificare l’arricchimento generato dall’IA prima di applicarlo?**

Sì. Ogni suggerimento include un’anteprima modificabile del nome e della descrizione di prodotto proposti. Puoi modificare l’arricchimento per allinearlo alla voce del tuo brand, correggere eventuali imprecisioni o incorporare un contesto aggiuntivo prima di applicarlo al catalogo.

**L’arricchimento cambierà ciò che i visitatori umani visualizzeranno nella mia vetrina?**

Sì, i visitatori umani visualizzeranno nella vetrina il nome e la descrizione di prodotto aggiornati, insieme a tutti gli altri canali che provengono dal catalogo Commerce. Questa scelta è intenzionale: l’obiettivo è migliorare la comprensione del prodotto ovunque, non solo da parte degli agenti IA, ma anche evitare rischi di cloaking.

**Cosa accade negli altri canali di vendita quando applico un arricchimento?**

Poiché l’arricchimento viene scritto direttamente nel catalogo Adobe Commerce, si propaga automaticamente a tutti i canali che utilizzano il tuo catalogo Commerce come fonte di verità, inclusi più vetrine, pipeline pubblicitarie e qualsiasi feed di prodotto LLM diretto. Ciò garantisce la coerenza del brand e informazioni prodotto coerenti per gli LLM che scansionano Internet per i tuoi prodotti.

**Posso eseguire il rollback di un arricchimento se il risultato non mi soddisfa?**

Sì. Puoi eseguire il rollback degli arricchimenti applicati in qualsiasi momento dalla vista Suggerimenti risolti, ripristinando il nome e la descrizione di prodotto originali nel catalogo Adobe Commerce.
