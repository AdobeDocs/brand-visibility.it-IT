---
title: Gestione dei brand
description: Scopri come utilizzare Gestione dei marchi per creare marchi, configurare mercati, gestire URL e connessioni e organizzare i prompt.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 2%

---


# Gestione dei brand

Gestione dei brand è la risorsa principale per configurare e gestire i brand monitorati in Adobe Brand Visibility. Da qui puoi creare marchi, configurare i mercati in cui il tuo marchio viene monitorato, gestire siti web e alias, organizzare prompt e tenere traccia di altri marchi nel tuo mercato.

Ogni Presenza dei brand, Prompt Strategy, Prompt Library e Opportunity in Adobe Brand Visibility è associato a un brand.

![Pagina Gestione marchi con l&#39;elenco dei marchi attivi e in sospeso](/help/dashboards/assets/brands-management-overview.png)

## Crea un brand {#create-a-brand}

Un brand rappresenta l’azienda, il prodotto o l’organizzazione che desideri monitorare nelle risposte generate dall’intelligenza artificiale.

Durante l’esperienza di prova, creerai un singolo marchio come parte dell’onboarding. Le edizioni migliorate supportano la creazione e la gestione di più marchi da Gestione marchi.

Per creare un marchio:

1. Passa a **Configurazione** > **Gestione marchi**.
1. Seleziona **Crea marchio**.
1. Inserisci il nome del brand.
1. Fornisci facoltativamente una descrizione.
1. Seleziona il settore.
1. Associa il brand a un sito web.
1. Seleziona **Crea**.

Puoi anche salvare un marchio come **In sospeso** prima di attivarlo, se è necessaria un&#39;ulteriore revisione.

![Aggiungi una creazione guidata marchio che mostra il passaggio di base con nome del marchio, descrizione e settore](/help/dashboards/assets/brands-management-create-brand.png)

## Configurare i mercati {#configure-markets}

I mercati definiscono dove Adobe Brand Visibility misura la vostra Presenza dei brand.

Ciascun mercato comprende:

* Paese
* Lingua
* Sito web

Puoi configurare più mercati per ogni marchio per monitorare il modo in cui il brand appare nelle diverse aree geografiche e lingue.

Le edizioni avanzate consentono inoltre di aggiungere facoltativamente un set iniziale di prompt basati su Semrush durante la creazione di un mercato.

![Aggiungi una finestra di dialogo di mercato con il paese, la lingua, il sito di mercato e un&#39;opzione per aggiungere prompt suggeriti basati su Semrush](/help/dashboards/assets/brands-management-configure-markets.png)

## Gestire gli URL del marchio {#manage-brand-urls}

Utilizza la scheda **URL** per gestire i siti Web associati al tuo marchio.

Gli URL del marchio determinano i siti web associati da Adobe Brand Visibility al tuo marchio quando si monitorano le Presenze dei brand e si generano informazioni approfondite.

Ogni URL ha uno dei seguenti stati:

| Stato | Descrizione |
|---|---|
| **Onboarded** | Il dominio è stato registrato con Adobe Brand Visibility. Adobe Brand Visibility può analizzare i contenuti del sito, generare opportunità di ottimizzazione nel sito e collegare funzionalità basate su CDN come Traffico agente e Traffico da referral. |
| **Sito non registrato** | L’URL è associato al brand solo per il tracciamento delle citazioni. Adobe Brand Visibility non analizza il contenuto del sito né genera opportunità nel sito fino a quando il dominio non viene acquisito. |

### Aggiungi un URL {#add-a-url}

Aggiungi un URL per associare un ulteriore sito web al tuo marchio.

L’aggiunta di un URL consente a Adobe Brand Visibility di riconoscere le citazioni e le menzioni per quel sito web come parte della tua Presenza dei brand. Tuttavia, l&#39;aggiunta di un solo URL **non** è integrata nel dominio per l&#39;analisi dei contenuti.

Alcuni esempi:

* Siti Web regionali
* Siti web dei prodotti
* Micrositi
* Profili social
* Origini di contenuto acquisite

### Eseguire l’onboarding di un dominio {#onboard-a-domain}

L’onboarding di un dominio ne effettua la registrazione con Adobe Brand Visibility per l’analisi e l’ottimizzazione dei contenuti.

Quando si esegue l’onboarding di un dominio, Adobe Brand Visibility può:

* Scansiona e analizza il contenuto del sito web.
* Generare opportunità di ottimizzazione nel sito.
* Connetti inoltro registro CDN.
* Informazioni su traffico e Traffico da referral agenti di superficie.
* Misura l’impatto delle ottimizzazioni implementate.

Durante la **prova**, hai acquisito **un dominio** come parte del processo di attivazione e onboarding della prova. Questo dominio diventa il sito web principale utilizzato per l’analisi dei contenuti durante la prova.

Nella **esperienza avanzata**, puoi integrare altri domini dalla scheda **URL**. Se un URL mostra **Sito non registrato**, sarà necessario integrare il dominio per sbloccare le funzionalità di analisi e ottimizzazione nel sito.

>[!NOTE]
>
>Un URL può essere associato a un brand senza essere integrato. In questo stato, Adobe Brand Visibility utilizza l’URL per il tracciamento delle citazioni, ma l’analisi nel sito, le opportunità di ottimizzazione e le funzionalità basate su CDN non sono disponibili fino a quando il dominio non viene acquisito.

## Gestire le connessioni {#manage-connections}

Dopo aver effettuato l’onboarding di un dominio, puoi configurare connessioni aggiuntive per tale URL.

Per gestire le connessioni:

1. Passa a **Configurazione** > **Gestione marchi**.
1. Seleziona un marchio.
1. Apri la scheda **URL**.
1. Seleziona un URL integrato.
1. Fare clic su **Gestisci connessioni**.

Le connessioni disponibili dipendono dall’URL selezionato.

![Riga URL onboarded con il pulsante Gestisci connessioni evidenziato](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Finestra di dialogo Gestisci connessioni con le schede Configurazione CDN, Console Google Search e Analytics](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### Configurazione CDN {#cdn-configuration}

Configura la tua CDN per abilitare le funzionalità di analisi del sito web e traffico AI.

Dalla scheda Configurazione CDN puoi effettuare le seguenti operazioni:

* Verifica che Adobe Brand Visibility possa accedere alle pagine pubbliche.
* Configura l’inoltro del registro CDN per abilitare le informazioni sul traffico agente e sul Traffico da referral.
* Configura il routing per supportare le distribuzioni di ottimizzazione basate su Edge. Per ulteriori dettagli, vedi [Ottimizza in Edge](/help/dashboards/optimize-at-edge/overview.md).

Per ogni funzionalità vengono visualizzati lo stato della connessione e l’avanzamento della configurazione. Per ulteriori dettagli, vedere [Inoltro log BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Connetti Google Search Console per arricchire Adobe Brand Visibility con i dati sulle prestazioni di ricerca.

Dopo aver collegato l’account, Adobe Brand Visibility può utilizzare le metriche della console di Google Search per fornire ulteriore contesto e ottimizzare le opportunità e le prestazioni di ricerca. Per ulteriori dettagli, vedere [Console di Google Search](/help/dashboards/customer-configuration.md#google-console).

### Analytics {#analytics}

Connetti il provider di analisi per misurare l’impatto aziendale del traffico basato sull’intelligenza artificiale.

I provider supportati includono:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Le integrazioni di Analytics consentono di generare rapporti su traffico da referral, coinvolgimento, conversioni e ricavi attribuiti al traffico generato dall’intelligenza artificiale.

## Gestire alias {#manage-aliases}

Gli alias rappresentano nomi alternativi per il brand che possono essere visualizzati nelle risposte generate dall’intelligenza artificiale.

Ad esempio, puoi configurare abbreviazioni, nomi di prodotti o varianti di brand di uso comune come alias. Le menzioni di questi alias vengono attribuite al marchio principale durante il calcolo della Presenza dei brand.

![Scheda Alias marchio senza alias configurati](/help/dashboards/assets/brands-management-aliases.png)

## Gestisci categorie {#manage-categories}

Le categorie organizzano le richieste di un marchio nei propri mercati. Offrono un modo coerente di organizzare, filtrare e creare rapporti sui prompt correlati, indipendentemente dal mercato in cui vengono tracciati.

Ogni categoria contiene una raccolta di prompt raggruppati per un tema comune.

* Nella **esperienza di prova**, i prompt sono organizzati in **Argomenti**.
* Nella **esperienza avanzata**, **Argomenti** sono stati rinominati in **Sottocategorie**, fornendo una struttura organizzativa più flessibile e mantenendo la stessa relazione con le categorie.

Utilizza la scheda **Categorie** per:

* Creare e gestire le categorie.
* Crea e gestisci argomenti (versione di prova) o sottocategorie (avanzate).
* Visualizza il numero di prompt assegnati a ciascuna categoria.
* Visualizzare i mercati in cui vengono tracciati i prompt nella categoria.

### Creare una categoria {#create-a-category}

Per creare una categoria:

1. Passa a **Configurazione** > **Gestione marchi**.
1. Seleziona il brand da gestire.
1. Apri la scheda **Categorie**.
1. Seleziona **Aggiungi categoria**.
1. Immettere un nome per la categoria.
1. Salva le modifiche.

>[!NOTE]
>
>Le categorie sono disponibili sia nella versione di prova che nelle esperienze avanzate. Nell&#39;esperienza avanzata, **Argomenti** sono stati rinominati in **Sottocategorie**. Gli argomenti esistenti vengono mantenuti e vengono visualizzati come sottocategorie all&#39;interno della categoria corrispondente dopo l&#39;aggiornamento.

![Gestisci la scheda Categorie con un elenco di categorie, conteggi dei prompt e mercati](/help/dashboards/assets/brands-management-categories.png)

## Tracciare altri marchi {#track-other-brands}

Puoi configurare altri marchi per fornire contesto per la tua Presenza dei brand.

Per ogni marchio tracciato, specifica:

* Nome del brand
* Sito web

Il tracciamento di altri marchi consente a Presenza dei brand di confrontare le tue prestazioni con quelle di altri marchi nello stesso mercato.

![Scheda di tracciamento di altri marchi con opzioni per caricare un CSV o aggiungere un altro marchio](/help/dashboards/assets/brands-management-track-other-brands.png)
